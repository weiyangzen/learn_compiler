# Research: sources/linux/tools/testing/selftests/kho/vmtest.sh

## Purpose

`vmtest.sh` builds and runs a QEMU-based Kexec Handover selftest. It creates a temporary kernel config, builds the target kernel and headers, compiles a static initrd init program, boots QEMU, and checks serial output for successful KHO restore.

## Important APIs and Data Structures

- Globals derive `test_dir`, `kernel_dir`, `tmp_dir`, `headers_dir`, and `initrd`.
- Sources `../kselftest/ktap_helpers.sh` for KTAP output.
- Functions: `usage()`, `cleanup()`, `skip()`, `fail()`, `build_kernel()`, `mkinitrd()`, `run_qemu()`, `target_to_arch()`, and `main()`.
- Architecture-specific config and QEMU variables are sourced from `x86.conf` or `arm64.conf`.

## Control Flow

`main()` parses build directory, job count, and target architecture options, emits KTAP plan 1, checks cross-compile requirements, sources the target config, builds a KHO-enabled kernel, installs headers, builds the static `/init`, creates an initrd with `/init` and `/kernel`, runs QEMU with `kho=on panic=-1`, and passes only if serial output contains `KHO restore succeeded`. Cleanup removes the temp directory and prints KTAP totals.

## Dependencies

It depends on bash, make, QEMU, target architecture config files, optional `CROSS_COMPILE`, kernel build infrastructure, `usr/gen_init_cpio`, static gcc support, installed headers, nolibc headers, and KVM/HVF/TCG QEMU accelerators.

## Integration Points

The script is the outer harness for `kho/init.c` and the kernel KHO debug/test configuration. It uses KTAP helpers so kselftest can parse the VM-level result.

## Risks

It modifies the chosen build directory `.config`, performs a full kernel build, and may be expensive. `set -ue` plus `trap skip ERR` turns many prep failures into skips, which is appropriate for infrastructure gaps but can hide real build regressions if not inspected. QEMU command/config variables are external to this file.

## Test and Build Signals

Signals are a KTAP plan with one result, successful kernel/header/initrd build, QEMU completion, serial log containing `KHO restore succeeded`, and cleanup ending with `ktap_finished()`.
