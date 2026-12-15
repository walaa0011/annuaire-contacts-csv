memeber: Rebouh Walaa.

Github repository link: https://github.com/walaa0011/annuaire-contacts-csv

pipeline succes: 
<img width="1258" height="424" alt="image" src="https://github.com/user-attachments/assets/6ee9ba1a-d430-44e4-954b-1fb10cbb9b6b" />


Image publication:  <img width="1718" height="839" alt="image" src="https://github.com/user-attachments/assets/9576fbb2-68fd-4711-b05b-cb30dbd3b4ce" />


Problems Encountered and Solutions Applied:

Project: annuaire-contact-csv
Environment: Kali Linux, GitHub Actions and Docker.
During the implementation of my project, I encountered several technical difficulties. Below are the main problems and the solutions I used or attempted.

1. Docker installation and configuration

Problem:
I had difficulties installing and configuring Docker on Kali Linux. I was also unfamiliar with some Docker commands.

Solution:
I worked on installing Docker and verifying its availability using:

sudo systemctl status docker
docker --version

I also used sudo when executing Docker commands that required administrator privileges.

2. Docker container deployment taking too long

Problem:
During the GitHub Actions workflow, the Deploy Docker Container step continued running without finishing.

Solution:
I started investigating the deployment process by checking the workflow execution and Docker configuration. I needed to verify whether the container was actually starting or whether the deployment command was stuck.

3. Docker image pull failure

Problem:
The Pull Docker Container step failed when GitHub Actions attempted to download the Docker image.

Solution:
I decided to test the image manually from Kali Linux to identify the source of the error:

sudo docker pull ghcr.io/wawaa/annuaire-contact-csv:latest

Depending on the error, I would investigate the image name, publication status or registry permissions.


4. Confusion between Docker Hub and GitHub Container Registry

Problem:
I was initially unsure where my Docker image was stored and whether I should use Docker Hub or GitHub Container Registry.

Solution:
I chose GitHub Container Registry (GHCR), which allows me to publish Docker images directly through GitHub Actions.

I identified the expected image address using my GitHub username and repository name:

ghcr.io/wawaa/annuaire-contact-csv:latest

5. Verifying image permissions and accessibility

Problem:
The image might not be publicly accessible, or authentication might be required to download it.

Solution:
I planned to verify the package visibility and GHCR permissions. If the package is private, I need to authenticate before pulling it

I must use a GitHub token with the appropriate package permissions and keep it private.

Conclusion:

I managed to identify the expected Docker image name and the registry where it should be published. I also learned how to inspect Docker images and containers directly from Kali Linux.

However, the image pull and deployment problems still require verification. My next step is to test the image manually, identify the exact error and apply the appropriate correction before completing the deployment.
