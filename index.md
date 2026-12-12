# Complete Guide to Installing and Using Nessus on Kali Linux
Nessus is a world-class vulnerability assessment tool used by security professionals to scan networks, detect misconfigurations,
find unpatched systems, and identify vulnerabilities before exploits happen.

Nessus automates the process of vulnerability scanning. Instead of manually checking every application, service, and system configuration, security professionals can use Nessus to examine a target system and generate a detailed report of potential security issues.

For example, if a Windows computer has outdated software or missing security updates, Nessus can identify these weaknesses and provide information about the associated vulnerabilities and possible solutions.

Nessus is commonly used in vulnerability management, penetration testing, system security assessments, and network security.

## How Does Nessus Work?

Nessus performs vulnerability assessments through the following process:
* **Target Selection:** The user specifies the IP address or hostname of the system to be scanned.
* **Port and Service Discovery:** Nessus identifies accessible network ports and running services.
* **Vulnerability Detection:** It checks for known vulnerabilities, outdated software, and insecure configurations.
* **Result Analysis:** It evaluates discovered security issues and assigns severity levels.
* **Report Generation:** It produces a report containing identified vulnerabilities, technical details, and recommended solutions.

## Nessus Scan Sequence:

<p align="center">
  <img src="screenshots/nessus_scan_seq.png.png">
</p>


---

## 2. Purpose, Features, and Importance in Cybersecurity

### Purpose of Nessus

The main purpose of Nessus is to identify vulnerabilities before attackers can exploit them.
Organizations use Nessus to evaluate their security posture, discover weaknesses, prioritize security improvements, and reduce the risk of cyberattacks.

### Major Features

| Feature | Description |
| :--- | :--- |
| Vulnerability Scanning | Identifies known security vulnerabilities in target systems. |
| Port Scanning | Identifies accessible network ports. |
| Service Detection | Detects services running on discovered ports. |
| Configuration Auditing | Checks systems for insecure configurations. |
| CVE Detection | Identifies vulnerabilities associated with known CVE records. |
| Risk Assessment | Assigns severity levels to discovered vulnerabilities. |
| Reporting | Generates detailed vulnerability assessment reports. |
| Plugin-Based Detection | Uses plugins to perform different security checks. |
| Credentialed Scanning | Uses authorized login credentials to inspect systems more deeply. |
| Remediation Guidance | Provides recommendations for fixing identified weaknesses. |

### Importance in Cybersecurity
Nessus is important because:

- It helps organizations identify security weaknesses before attackers discover them.
- It reduces the time required for vulnerability assessments.
- It helps security teams prioritize critical vulnerabilities.
- It supports regular security assessments and compliance activities.
- It provides technical information that helps administrators fix security problems.
- It helps SOC and vulnerability management teams understand the security condition of their systems.

## Step 1: Download the Nessus Package

Nessus is a proprietary tool, meaning it cannot be installed directly via apt install. You must download the official Debian package.
  * Head over to the official Tenable Nessus Downloads page.
  * Download the latest Linux installation package for Debian/Kali (usually ends with -debian10_amd64.deb or similar).
  * Alternatively, move the package to your machine or download it via the terminal (replace the URL with the latest version link if needed)

                                             wget https://tenable.com
<p align="center">
  <img src="screenshots/nessus_download.png">
</p>


## Step 2: Install Nessus via Terminal
Once the .deb file is downloaded, use the Debian Package Manager (dpkg) to complete the installation.

  * **Navigate to your downloads directory**
    
                                                 cd ~/Downloads

<p align="center">
  <img src="screenshots/cd_nessus.png">
</p>

  * **Run the installation package using sudo privileges**

                                  sudo dpkg -i Nessus-10.8.3-debian10_amd64.deb



## Step 3: Start and Enable the Nessus Service

Nessus runs as a web-based local daemon. After installation, the service is stopped by default.

   * **Start the Nessus system service daemon**

                                          sudo systemctl start nessusd


   * **Enable the service to launch automatically every time you power on Kali Linux**
    
                                         sudo systemctl enable nessusd
    
   * **Verify that the service is running actively**
     
                                         sudo systemctl status nessusd
<p align="center">
  <img src="screenshots/nes_active.png">
</p>


## Step 4: Access the Web interface & Activation

Nessus utilizes a local web server interface listening on Port 8834 over SSL (https).
    * **Open your Kali Linux web browser and navigate to**
    
                                          https://localhost:8834/

**Note:** You might encounter an SSL certificate warning screen. Click Advanced and then click Accept the Risk and Continue).

1. Choose Nessus Essentials (the free-tier package which permits scanning up to 16 commercial IP addresses).
2. Input your email address to receive your free personal Activation Code.
3. Create your primary Administrator Username and Password to complete the setup wizard.
4. Wait for the program to download and compile its extensive vulnerability Plugins database (this step can take up to 20-30 minutes).

<p align="center">
  <img src="screenshots/nes_window.png">
</p>


## Step 5: Run a Real-Life Vulnerability Scan

Once compilation finishes, you can configure your first target infrastructure evaluation.

  **1\. Build a New Target Plan**

   * Click on New Scan in the upper right-hand corner.
   * Choose the Basic Network Scan configuration blueprint.

<p align="center">
  <img src="screenshots/nessus_scans.jpg">
</p>
    

  **2\. Configure Real-World Scoping**

  Fill out the parameters inside the target module:
  
   * **Name:** Internal Home Network Lab
   * **Description:** Vulnerability assessment check on the router and local sandbox machine.
   * **Targets:** Enter your target subnet range or single machine IP (e.g., your local home router at 192.168.1.1 or a sandbox machine at 192.168.1.50).

  **3\. Launch and Watch Live**

   * Click the Save drop-down array option and select Launch to initiate your live analysis packet delivery.
   * Click directly on your running item instance to see real-time updates inside the dashboard.

# Step 6: Analyzing the Real-World Scan Results

When your assessment wraps up, Nessus groups discovered vulnerabilities under color-coded threat bands:

<p align="center">
  <img src="screenshots/Nessus_scan.jpg">
</p>

* **Critical (Red)**: Severe unpatched vulnerabilities or remote code execution risks (e.g., Log4Shell or EternalBlue). Immediate mitigation required.
* **High (Orange)**: Dangerous configuration oversights, directory traversals, or outdated encryption types.
* **Medium (Yellow):** Minor cryptographic flaws or sensitive cleartext data transmission channels.
* **Low/Info (Green/Blue):** Open system ports, network configuration banners, and target environmental data.

### One more example of a scan

<p align="center">
  <img src="screenshots/nessus_scan.png">
</p>

# Step 7: Exporting Your Vulnerability Report

To share findings with network administrators or attach your threat logs to an assessment portfolio:
1. Click into the complete assessment instance page.
2. Click the Report button in the dashboard action panel.
3. Select PDF or HTML report format layouts.
4. Choose the Executive Summary options preset for structured documentation or Custom fields for fine-grained raw data analysis files.

## Useful Troubleshooting Commands
1. Check IP configuration:

                                                              ipconfig

2. Check network connectivity:

                                                          ping <target-ip>

3. Display active connections and listening ports:

                                                           netstat -ano

4. Display the process associated with a port:

                                                  tasklist /FI "PID eq <process-id>"

5. Check whether the Nessus web interface is reachable:

                                                curl -k -I https://localhost:8834/

**These commands help identify basic networking, connectivity, and service-related problems.**


## Conclusion

Nessus is a powerful vulnerability assessment tool that helps cybersecurity professionals identify security weaknesses in computer systems, servers, and networks.
Through its scanning capabilities, plugin-based detection, vulnerability analysis, and reporting features, Nessus makes it easier to understand and manage security risks.
During these practical exercises, we explored the installation and configuration of Nessus, performed vulnerability scans, analyzed open ports and services, investigated CVEs and severity levels, examined credentialed scanning, and verified vulnerability remediation.
Learning Nessus provides a useful foundation for vulnerability management, penetration testing, network security, and SOC operations.
The most important lesson is that vulnerability scanning is not just about finding security weaknesses. It is about understanding their impact, prioritizing risks, fixing problems, and verifying that systems are secure.




                                                 
