<div align="center">

# ⚙️ Learn Jenkins CI/CD by Actually Building It

### A free, hands-on course that takes you from "what even is Jenkins?" to running real CI/CD pipelines with Docker, agents and GitHub.

[![GitHub stars](https://img.shields.io/github/stars/theshubhamgour/jenkins-tutorial?style=social)](https://github.com/theshubhamgour/jenkins-tutorial)
[![GitHub forks](https://img.shields.io/github/forks/theshubhamgour/jenkins-tutorial?style=social)](https://github.com/theshubhamgour/jenkins-tutorial/fork)
[![YouTube channel](https://img.shields.io/badge/Subscribe-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/shubhamgourtech?sub_confirmation=1)

<a href="https://www.youtube.com/watch?v=qB0fR-ygQR4">
  <img src="./assets/jenkins-course-thumbnail.jpg" alt="Jenkins full course in one shot by Shubham Gour. Click to watch the course on YouTube." width="760" />
</a>

**[▶ Watch the course](#-the-course)** &nbsp;·&nbsp; **[🚀 Start in 2 steps](#-start-in-2-steps)** &nbsp;·&nbsp; **[✅ Test yourself](#-can-you-answer-these)**

⭐ **Star this repo to save it for later. It also helps other learners find it.**

</div>

---

## 👋 Why this course?

Many Jenkins tutorials show you where to click. This one shows you **why** each step exists and **what to do when a build goes red**.

- 🧠 **Simple explanation first:** every concept starts with a real-world analogy before any Jenkinsfile.
- ⌨️ **You write the pipelines:** you build each Jenkinsfile stage by stage instead of copying a finished one.
- 💥 **Break things on purpose:** you see real failures, like port clashes, Docker permission errors and offline agents, and fix them the way DevOps engineers do on the job.
- 🧩 **Three real projects:** Python Flask, React and Java Maven apps go from a Git push to a running container.
- 📂 **Code for every lesson:** each module has its own notes and the exact Jenkinsfiles from the video, ready for revision.
- 💸 **Completely free:** there's no sign-up and no paywall.

## 🎯 Who it's for

| If you are... | You'll get... |
| :-- | :-- |
| 🌱 **New to CI/CD** | A clear path from your first job to production-style pipelines |
| 🐳 **Comfortable with Docker** | The next step: building and shipping images automatically |
| 👩‍💻 **A developer** | Pipelines that build, test and deploy your own apps on every commit |
| 🎓 **Preparing for DevOps or release engineering interviews** | Hands-on projects for your résumé and notes you can revise from |

**You'll need** basic Linux command-line skills, Git and some Docker. New to Git? Watch the [Git & GitHub one-shot](https://www.youtube.com/watch?v=XcDQaTYJCLA) first.

---

## 🗺️ Your learning path

**🧱 CI/CD basics → ☁️ Install Jenkins → 🧩 Freestyle jobs → 📜 Pipeline as code → 🐳 Docker in pipelines → 🖥️ Agents → 🔐 Credentials and RBAC → 🔗 Webhooks, shared libraries and multibranch → 🚀 Real projects**

By the end, you'll be able to:

- ✅ Explain CI, Continuous Delivery and Continuous Deployment
- ✅ Install and configure Jenkins on a Linux server (AWS EC2)
- ✅ Build Freestyle jobs with SCM polling, parameters and email notifications
- ✅ Write declarative and scripted pipelines in a Jenkinsfile
- ✅ Build, test and push Docker images from a pipeline
- ✅ Connect worker nodes over SSH and run builds on them
- ✅ Store secrets safely and control who can do what with RBAC
- ✅ Trigger builds from GitHub webhooks and reuse code with shared libraries

---

## 🚀 Start in 2 steps

**1. Get the code.** [Fork this repo](https://github.com/theshubhamgour/jenkins-tutorial/fork) to keep your own copy, then clone it:

```bash
git clone https://github.com/<your-username>/jenkins-tutorial.git
cd jenkins-tutorial
```

**2. Install Jenkins.** Open **[Module 1](./1-installation)**, set up Jenkins on a Linux VM and follow along with the video.

> 💡 **Get the most from it:** watch in order, keep your Jenkins open, and type the Jenkinsfiles yourself. Typing them is how the syntax sticks.

---

## 📚 The course

**[▶ Watch the full course on YouTube (6+ hours)](https://www.youtube.com/watch?v=qB0fR-ygQR4)**

> ✅ **Track your progress:** the lists below are checklists. In your fork, change `[ ]` to `[x]` in this file as you finish each module. Each **▶ Watch** link jumps to that part of the video.

### 🧭 Start here

- [ ] Course introduction · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4)
- [ ] What is Jenkins and why use it? · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=87s)
- [ ] CI, Continuous Delivery and Continuous Deployment · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=367s)

### 🧱 Setup and Freestyle jobs

- [ ] **1.** [Install Jenkins on Linux (AWS EC2)](./1-installation) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=735s)
- [ ] First login, plugins and the built-in node · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=1080s)
- [ ] Freestyle projects: SCM, Poll SCM and build steps · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=2039s)
- [ ] Parameterized builds and email notifications · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=4193s)

### 📜 Pipeline as code

- [ ] **2.** [Declarative vs scripted pipelines](./2-Jenkins-pipeline) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=5437s)
- [ ] **3.** [Multi-stage pipeline for a Java app with Maven and Docker](./3-java-jenkins-docker-app) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=7482s)
- [ ] **4.** [Docker build and push from a pipeline (Python app)](./4-python-jenkins-docker-app) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=8185s)
- [ ] Pipeline Syntax generator · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=9313s)

### 🖥️ Distributed builds

- [ ] **5.** [Master–agent architecture and SSH agents](./5-Agent-Setup) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=12621s)
- [ ] **6.** [Running Docker pipelines on an agent](./6-Agent-execution) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=13949s)

### 🔐 Security

- [ ] **7.** [Credentials and environment variables](./7-Environment-Variables) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=15113s)
- [ ] Users and role-based access control (RBAC) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=17171s)

### 🔗 Automation at scale

- [ ] **11.** [Remote build triggers and GitHub webhooks](./11-github-webhook) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=20550s)
- [ ] **12.** [Jenkins shared libraries](./12-jenkins-shared-library) · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=21341s)
- [ ] Multibranch pipelines · [▶ Watch](https://www.youtube.com/watch?v=qB0fR-ygQR4&t=22538s)

### 🚀 Real-world projects

- [ ] **8.** [Project 1: Python Flask app with Docker](./8-Project-1-Python-Flask-App) · [Project repo](https://github.com/theshubhamgour/flask-portfolio)
- [ ] **9.** [Project 2: React GitHub Profile Summarizer](./9-Project-2-React-github-summarizer) · [Project repo](https://github.com/theshubhamgour/github-profile-summarizer)
- [ ] **10.** [Project 3: Java Maven CI/CD](./10-Project-3-maven-jenkins-cicd) · [Project repo](https://github.com/theshubhamgour/maven-jenkins-cicd-demo)

---

## ✅ Can you answer these?

Try these before and after the course. Each answer is in the module linked next to it.

1. What's the difference between Continuous Delivery and Continuous Deployment? ([Start here](#-start-here))
2. Why should you never put a password inside a Jenkinsfile, and what should you use instead? ([Module 7](./7-Environment-Variables))
3. What's the difference between a declarative and a scripted pipeline? ([Module 2](./2-Jenkins-pipeline))
4. Why does `docker build` fail with "permission denied" on a new agent, and how do you fix it? ([Module 6](./6-Agent-execution))
5. Why run builds on agents instead of the Jenkins controller? ([Module 5](./5-Agent-Setup))
6. How does a GitHub webhook trigger a Jenkins build? ([Module 11](./11-github-webhook))
7. When would you move pipeline code into a shared library? ([Module 12](./12-jenkins-shared-library))
8. Why tag Docker images with the build number instead of only `latest`? ([Module 4](./4-python-jenkins-docker-app))

---

## 🤝 Contributing

Spotted a typo, a broken command or a Jenkinsfile that fails on a newer Jenkins version? Please [open an issue](https://github.com/theshubhamgour/jenkins-tutorial/issues) or send a pull request.

Keep pull requests focused on one module and in line with what the video teaches, and mention the Jenkins version you tested with.

## 📖 Official documentation

- [Jenkins documentation](https://www.jenkins.io/doc/)
- [Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Using credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Using agents](https://www.jenkins.io/doc/book/using/using-agents/)
- [Shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)

---

<div align="center">

## 🙌 If this helped you

⭐ **[Star this repo](https://github.com/theshubhamgour/jenkins-tutorial)** · 🍴 **[Fork it](https://github.com/theshubhamgour/jenkins-tutorial/fork)** · 📣 **Share it with someone learning DevOps**

**Made with ❤️ by [Shubham Gour](https://github.com/theshubhamgour)**

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/shubhamgourtech?sub_confirmation=1)
[![Connect on LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/theshubhamgour/)
[![Follow on Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/theshubhamgour/)
[![Follow on X](https://img.shields.io/badge/X-Follow-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/theshubhamgour)

#theshubhamgour #shubhamgour

</div>
