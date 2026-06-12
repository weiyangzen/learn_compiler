# Research: sources/llvm-project/lldb/scripts/lldb-test-qemu/rootfs.sh

## Purpose
This shell script creates an Ubuntu root filesystem image for ARM or AArch64 LLDB/QEMU testing. It builds a raw ext4 image, bootstraps Ubuntu into it, and installs basic runtime packages and a sudo-enabled user.

## Important APIs/data structures
Key shell functions are `print_usage`, `invalid_arg`, and `update_repositories`. Runtime variables include `rfs_arch`, `rfs_distro`, `rfs_size`, and `image_name`.

## Control flow
The script parses `--arch`, `--distro`, `--size`, and `--help`, validates required arguments and image-size syntax, prompts before `apt update`, installs host tools, creates an image with `qemu-img`, formats and mounts it, runs `qemu-debootstrap`, configures locale, package repositories, DNS, SSH, and user accounts inside the chroot, then unmounts and removes the mount directory.

## Dependencies
It depends on Bash, `sudo`, `apt`, `qemu-img`, `mkfs.ext4`, loop mounting, `qemu-debootstrap`, `chroot`, and Ubuntu package infrastructure. It supports `armhf` and `arm64` rootfs architecture names.

## Integration points
The image produced by this script is intended for `run-qemu.sh` as the `--rootfs` image. It complements `setup.sh`, which builds QEMU and Linux kernel images.

## Risks
The script requires root privileges and manipulates loop-mounted filesystem images. Partial failures could leave mounted directories behind because there is no trap cleanup. It appends a public DNS resolver and creates a user matching `$USER`, which may not fit all environments.

## Test/build signals
Success is a `<distro>-<arch>-rootfs.img` file that mounts cleanly and boots under QEMU. Build-time signals are successful package installation, bootstrap completion, chroot commands, and unmount.
