# Vivek Jaiswar

I build infrastructure-heavy products end to end: cloud desktops, live camera streaming with on-prem AI analytics, and storage that mounts like a local drive. TypeScript and NestJS on the backend, React on the web, Go, Flutter or Kotlin when a native client is the right answer.

## What I build

Multi-tenant SaaS backends, real-time video pipelines, and the console layer that makes them usable: provisioning, plans and billing, partner reselling, roles, and audit trails. Most of it runs on Linux, in Docker, on servers I set up myself.

## Skills

**Languages**: TypeScript, JavaScript, Go, Python, Dart, Kotlin, SQL
**Backend**: Node.js, NestJS, Express, FastAPI, REST APIs, TypeORM, Prisma, JWT / OAuth2 / OIDC, TOTP two-factor, rate limiting
**Frontend**: React, Next.js, Vite, Tailwind CSS, TanStack Query
**Clients**: Flutter, React Native (Expo), Kotlin + Jetpack Compose, Electron
**Data**: PostgreSQL, Redis, SQLite, S3-compatible object storage
**Video and AI**: RTSP / RTMP ingestion, MediaMTX, WebRTC (WHEP), HLS, NVENC transcoding, ONVIF; YOLOv8, RTMO pose, OSNet re-identification, ONNX Runtime, PyTorch, local vision-language checks through llama.cpp
**Infra and DevOps**: Linux, Docker and Compose, Nginx, GCP, AWS, Terraform, libvirt/KVM + QEMU, Tailscale, GitHub Actions CI/CD, Prometheus, Grafana
**Integrations**: Razorpay payments, Firebase Cloud Messaging, Web Push (VAPID), transactional email

## Projects

### Camera Engine
Multi-tenant live camera streaming plus AI video analytics that runs on your own GPU instead of someone else's cloud. RTSP and RTMP ingestion with MediaMTX, on-demand NVENC transcode down to WebRTC, HLS and low-bandwidth streams, partner provisioning and billing APIs, and detectors for intrusion, unattended parcels, fall, spill, fight, footfall, person re-identification and face counting. Every alert carries a clip from a ring buffer, and retention and audit rules are built in rather than bolted on.
Stack: NestJS, TypeORM, PostgreSQL, MediaMTX, S3-compatible storage, React + Vite, Python, ONNX, PyTorch, llama.cpp

### Cloud PC
A cloud desktop you subscribe to and launch in the browser or a native client. Per-subscription VM provisioning, partner reselling through activation codes with each partner seeing only its own customers, Guacamole and Moonlight streaming paths, staff and partner consoles with role levels, and Prometheus metrics on the side.
Stack: NestJS, TypeORM, PostgreSQL, Redis, React + Vite + Tailwind CSS, Electron, Kotlin and Jetpack Compose, Guacamole, Terraform on GCP

### ZDrive
Cloud storage that mounts as a real drive on Windows, macOS and Linux. Files download on demand by byte range into a size-capped local cache, and a stale write comes back as a conflict instead of quietly overwriting someone else's change. Editor lock files never sync, and an atomic save lands as a new version instead of a delete.
- **zdrive-desktop** ([repo](https://github.com/vivekjaiswar/zdrive-desktop)): Go client built on rclone's mount and VFS cache with its own storage backend, a Windows installer that provisions WinFsp, and an NFS mount on macOS with no macFUSE.
- **Backend**: NestJS and Prisma API over PostgreSQL with S3-compatible object storage, presigned uploads, browser-approved device login, Google sign-in, TOTP, and a trash that keeps deleted files recoverable.
- **zdrive-mobile** ([repo](https://github.com/vivekjaiswar/zdrive-mobile)): Expo / React Native app with secure-store sessions, background uploads and biometric unlock.
- **Web**: Next.js and Tailwind dashboard.

### eKYC Platform
Multi-tenant KYC onboarding for lenders and fintechs: self-serve organisation signup, an admin dashboard, per-organisation API keys with a sandbox mode, 2FA, and verification flows that don't need the end subject to hold a platform account.
Stack: FastAPI, PostgreSQL, SQLAlchemy, React

## How I work

- One scoped branch per change, and a pull request only merges when typecheck, lint, tests and detector self-tests are all green.
- A merge to main deploys production, with a watch window and automatic rollback if the boot test fails.
- The docs live in the repo next to the code: architecture, runbooks, API guides, and the decisions behind them.
- Security gets reviewed on purpose, not assumed: encrypted per-camera credentials, SSRF guards on device discovery, rate limits, retention windows, and audit logs.

## Connect

- [LinkedIn](https://www.linkedin.com/in/vivekjaiswar/)
