# Home Lab Build Notes

Isolated security lab on VMware ESXi for vulnerability assessment and AI security practice.

## Network
- Isolated vSwitch with no physical uplink, port group LAB-NET
- OPNsense firewall routes the lab to the internet and blocks the home network
- Lab subnet: 10.10.10.0/24
- Metasploitable is blocked from the internet

## VMs
| VM | OS | Role | IP |
|---|---|---|---|
| fw01 | OPNsense | Firewall and router | 10.10.10.1 |
| kali01 | Kali Linux | Attacker | DHCP |
| meta01 | Metasploitable 2 | Vulnerable Linux target | 10.10.10.50 |
| dc01 | Windows Server | Domain controller (lab.local) | 10.10.10.10 |
| win11-01 | Windows 11 Enterprise | Domain workstation | 10.10.10.20 |

## Lessons learned
Lab completely setup. Issues encountered had to do with a wrong port number 8000 instead of 8080 and that was fixed. 
