# NGINX Ansible Role (RHEL + Ubuntu) with Molecule

This project provides an **Ansible role** to install and manage **NGINX** on both **Red Hat Enterprise Linux (RHEL)**-based systems and **Ubuntu/Debian** systems. It includes **Molecule tests** to validate the role using Docker containers.

---

## 📦 Features

* Installs NGINX on:

  * RHEL / Rocky Linux / CentOS (yum/dnf)
  * Ubuntu / Debian (apt)
* Starts and enables the NGINX service
* Cross-platform support using Ansible facts
* Molecule-based testing with Docker
* Simple and extensible structure

---

## 📁 Project Structure

```
nginx-role/
├── tasks/
│   └── main.yml
├── handlers/
│   └── main.yml
├── defaults/
│   └── main.yml
├── molecule/
│   └── default/
│       ├── molecule.yml
│       ├── converge.yml
│       └── verify.yml
```

---

## ⚙️ Requirements

* Ansible
* Python 3
* Molecule
* Docker

---

## 🔧 Installation

### 1. Clone the repository

```
git clone <your-repo-url>
cd nginx-role
```

### 2. Create virtual environment

```
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```
pip install --upgrade pip
pip install ansible molecule molecule-docker docker
```

---

## 🧪 Running Tests (Molecule)

Run the full test cycle:

```
molecule test
```

This will:

1. Create Docker containers (Ubuntu + Rocky Linux)
2. Apply the role
3. Verify NGINX installation
4. Destroy containers

---

## ▶️ Usage (Ansible Playbook)

Example playbook:

```
- name: Install NGINX
  hosts: webservers
  become: true
  roles:
    - role: nginx-role
```

---

## ⚠️ Notes

### RHEL-based systems

Some distributions may require EPEL repository:

```
- name: Enable EPEL
  yum:
    name: epel-release
    state: present
```

### WSL + Docker

If using WSL:

* Ensure Docker Desktop is running
* Enable WSL integration

---

## 🧠 How it works

* Uses `ansible_facts['os_family']` to detect OS
* Chooses correct package manager (apt or yum)
* Ensures NGINX service is running

---

## 🐞 Troubleshooting

### Molecule driver not found

```
pip install molecule-docker
```

### Docker permission error

```
sudo usermod -aG docker $USER
```

### Command not found (molecule)

```
source venv/bin/activate
```

---

## 🚀 Future Improvements

* Add SSL (Let's Encrypt)
* Add firewall rules (ufw/firewalld)
* Add SELinux support
* Add advanced configuration templates
* Add Testinfra validation

---

## 📄 License

MIT License

---

## 👤 Author

Venkat
