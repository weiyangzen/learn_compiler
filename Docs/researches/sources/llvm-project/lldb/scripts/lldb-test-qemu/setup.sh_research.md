# Research: sources/llvm-project/lldb/scripts/lldb-test-qemu/setup.sh

## Purpose
This shell script prepares a local QEMU testing environment by optionally building QEMU and ARM/AArch64 Linux kernels from source. It can also remove generated source/build directories.

## Important APIs/data structures
Functions include `print_usage`, `update_repositories`, `check_dir_exists`, `invalid_arg`, `build_qemu`, `build_linux`, and `clean`. User options populate `KERNEL_ARCH` and `QEMU`.

## Control flow
The script parses `--kernel`, `--qemu`, `--clean`, and `--help`. `--clean` removes `linux.git`, `linux.build`, and `qemu.git`. Otherwise it prompts before updating apt repositories, then conditionally builds Linux by cloning/updating expectations, configuring per-architecture output directories and cross compilers, and running parallel `make`; it conditionally builds QEMU by cloning QEMU and configuring ARM/AArch64 system targets.

## Dependencies
It depends on Bash, `sudo apt`, `git`, native build tools, QEMU build dependencies, Linux kernel build dependencies, and cross compilers `gcc-arm-linux-gnueabihf` or `gcc-aarch64-linux-gnu`.

## Integration points
The outputs are consumed by `run-qemu.sh` through default paths `qemu.git/arm-softmmu`, `qemu.git/aarch64-softmmu`, and `linux.build/<arch>`. It supports the LLDB QEMU testing setup documented by this script family.

## Risks
`clean` uses recursive deletion in the current working directory. Existing `qemu.git` or `linux.git` directories are not updated, only accepted or rejected interactively. The script assumes Debian/Ubuntu package names and network access for cloning and package installation.

## Test/build signals
Success signals are completed QEMU binaries and Linux kernel images under expected directories. Failures are typically missing packages, clone failures, cross-compiler issues, kernel config/build errors, or QEMU configure errors.
