# Linux System Hardening Lab

## Project Overview
Performed Linux system hardening within a Kali Linux virtual environment to reduce the system's attack surface, strengthen authentication policies, restrict unauthorized network access, and establish persistent security controls.

## Tools and Technologies
- Kali Linux
- Oracle VirtualBox
- Linux Terminal
- OpenSSH
- iptables
- ip6tables
- systemd
- NetworkManager

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Network | CyberLab - Internal Network |
| Kali IP Address | 192.168.100.10 |
| Test Machine | Metasploitable |
| Test Machine IP | 192.168.100.20 |

## 1. Initial System Assessment

Created a virtual machine snapshot before implementing security changes. Reviewed the operating system, kernel version, user privileges, running services, and open network ports.

![System Baseline](01-System-Baseline.png)

![Running Services Before](02-Running-Services-Before.png)

![Open Ports Before](03-Open-Ports-Before.png)

## 2. User Account and Password Security

Reviewed administrative privileges, sensitive system file permissions, and existing password policies.

![User Permissions](04-User-Permissions-Before.png)

Configured the following demonstration password policies:

| Security Control | Configuration |
|---|---|
| Maximum Password Age | 90 days |
| Minimum Password Age | 1 day |
| Expiration Warning | 14 days |

![Password Policy](05-Password-Policy-After.png)

These password expiration settings demonstrate Linux account administration rather than universal password security best practices.

## 3. SSH Security Hardening

Reviewed and modified the OpenSSH server configuration to strengthen authentication security.

| Security Control | Before | After |
|---|---|---|
| Root Login | prohibit-password | no |
| Password Authentication | yes | no |
| Public Key Authentication | yes | yes |
| Maximum Authentication Attempts | 6 | 3 |
| Empty Passwords | no | no |

![SSH Before](06-SSH-Configuration-Before.png)

![SSH After](07-SSH-Configuration-After.png)

Validated the SSH configuration using sshd syntax and configuration checks. The SSH service remained inactive to avoid unnecessary remote access exposure.

## 4. Service Hardening

Reviewed 18 enabled system services and identified ModemManager as unnecessary for the virtual lab environment.

Disabled the service and verified that it was inactive and disabled at startup.

![Enabled Services Before](08-Enabled-Services-Before.png)

![Service Hardening After](09-Service-Hardening-After.png)

## 5. IPv4 Firewall Configuration

Implemented a host-based firewall using iptables.

| Chain | Before | After |
|---|---|---|
| INPUT | ACCEPT | DROP |
| FORWARD | ACCEPT | DROP |
| OUTPUT | ACCEPT | ACCEPT |

Configured rules to allow:
- Loopback communication
- Established and related connections
- ICMP echo requests from the authorized lab subnet

![Firewall Before](10-Firewall-Configuration-Before.png)

![Firewall After](11-Firewall-Configuration-After.png)

Verified connectivity to Metasploitable and confirmed that the local OpenVAS web server remained accessible.

![Connectivity Test](12-Firewall-Connectivity-Test.png)

## 6. IPv6 Firewall Configuration

Implemented IPv6 firewall protection using ip6tables, including loopback traffic, established connections, and ICMPv6 communication.

Configured default DROP policies for incoming and forwarded traffic while permitting outgoing traffic.

![IPv6 Firewall](13-IPv6-Firewall-Configuration.png)

## 7. Persistent Firewall Configuration

Saved IPv4 and IPv6 firewall rules to:

- /etc/iptables/rules.v4
- /etc/iptables/rules.v6

Created a custom systemd service named lab-firewall.service to automatically restore the firewall rules during system startup.

![Firewall Persistence Service](14-Firewall-Persistence-Service.png)

Restarted Kali Linux and verified that both firewall configurations remained active.

![Persistence Verification](15-Firewall-Persistence-Verification.png)

## 8. Troubleshooting and Resolution

During firewall connectivity testing, Metasploitable was unreachable because its temporary IPv4 address was no longer assigned.

Identified the issue by reviewing network interface configurations, restored the target's IP address, and successfully verified connectivity without removing the firewall protections.

## 9. Final Security Verification

Reviewed running services and open network ports following system hardening.

![Running Services After](16-Running-Services-After.png)

![Open Ports After](17-Open-Ports-After.png)

![Final System Verification](18-Final-System-Verification.png)

## Verification Results

| Test | Result |
|---|---|
| SSH Configuration Validation | Passed |
| Unnecessary Service Disabled | Passed |
| IPv4 Firewall Configuration | Passed |
| IPv6 Firewall Configuration | Passed |
| Firewall Persistence After Reboot | Passed |
| Network Connectivity | Passed |
| Network Packet Loss | 0% |
| Local OpenVAS Web Server Reachability | Passed |
| Failed Systemd Units | 0 |

## Skills Demonstrated

- Linux system administration
- System security hardening
- User account administration
- Password policy configuration
- SSH security configuration
- Service management
- IPv4 and IPv6 firewall administration
- Stateful packet filtering
- Systemd service configuration
- Network troubleshooting
- Security control verification
- Technical documentation

## Project Limitations

This project was performed within an isolated virtual lab. Security controls were configured and verified locally. A comprehensive compliance audit, remote firewall enforcement test, and post-hardening vulnerability assessment were outside the scope of this project.

## Conclusion

Successfully implemented and verified multiple Linux security controls, reduced unnecessary service exposure, strengthened SSH authentication settings, and established persistent firewall protection while maintaining essential lab network connectivity.

## Authorization

All activities were conducted on personally controlled virtual machines within an authorized educational lab environment.
