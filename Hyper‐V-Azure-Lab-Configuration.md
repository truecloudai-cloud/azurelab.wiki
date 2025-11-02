# Hyper-V to Azure environment Configuration# 
* Domain Controllers: 2 VMs (DC01, DC02) - 2 vCPU, 4GB RAM, 120GB
* FS01 (2 vCPU, 4GB RAM, 60GB OS + 200GB Data Disk) - File Server, DFS Namespace
* RRAS01 (2 vCPU, 2GB RAM, 60GB OS Disk) - VPN/Routing Server (2 vNICs)
* CA01 (2 vCPU, 2GB RAM, 60GB OS Disk) - Optional Certificate Authority for PKI practice.
* IIS01 (2 vCPU, 4GB RAM, 60GB OS Disk) - Web Server
* IIS02 (2 vCPU, 4GB RAM, 60GB OS Disk) - Web Server (for load balancer practice)
* SQL01 (4 vCPU, 8GB RAM, 60GB OS + 100GB Data Disk) - SQL Server (Developer Edition is free for dev/test)
* AZURE-ARC-01 (2 vCPU, 4GB RAM, 60GB OS Disk) - Server to onboard to Azure Arc for hybrid management
* AAD-CONNECT (2 vCPU, 4GB RAM, 60GB OS Disk) - Dedicated server for Azure AD Connect sync
* SCVMM (4 vCPU, 8GB RAM, 120GB OS Disk) - Optional System Center Virtual Machine Manager for private cloud management