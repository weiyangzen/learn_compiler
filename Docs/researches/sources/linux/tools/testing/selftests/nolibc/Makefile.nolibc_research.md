# Research: sources/linux/tools/testing/selftests/nolibc/Makefile.nolibc

## Purpose
Builds and runs the nolibc selftest binary across native, QEMU user-mode, and QEMU system-mode environments. It also knows how to generate a nolibc sysroot, assemble an initramfs, configure a target kernel, and summarize `nolibc-test` output.

## Important APIs/Data Structures
The main interfaces are make targets such as `sysroot`, `nolibc-test`, `libc-test`, `run-user`, `run`, `rerun`, `report`, and `clean`. Key variables include `XARCH`, `ARCH`, `IMAGE`, `DEFCONFIG`, `QEMU_ARCH`, `QEMU_ARGS`, `CFLAGS_*`, `LDLIBS_*`, `TEST`, `OUTPUT`, and `REPORT`.

## Control Flow
The file derives `srctree` and `objtree`, maps user-facing `XARCH` variants to kernel `ARCH`, selects kernel image names and default configs, and computes QEMU arguments. Build targets first create a sysroot from `tools/include/nolibc`, compile `nolibc-test` with `-nostdlib -nostdinc -static`, optionally build a libc-linked comparison binary, then run locally or under QEMU and pipe `run.out` through the awk `REPORT` summarizer.

## Dependencies
Depends on top-level kernel make infrastructure, `tools/scripts/utilities.mak`, `scripts/Makefile.compiler`, `tools/scripts/Makefile.include`, `Makefile.include`, QEMU system/user binaries, cross compilers, `gen_init_cpio`, and the nolibc test sources listed by `NOLIBC_TEST_SOURCES`.

## Integration Points
This file is the nolibc suite's architecture adapter between kselftest, kernel builds, nolibc headers, QEMU, and `run-tests.sh`. Kernel command-line `NOLIBC_TEST=` values are derived from `TEST` to select test ranges inside the init process.

## Risks
Architecture tables are large and easy to desynchronize from kernel, QEMU, or crosstool naming. `O=` must be absolute. Some tests are architecture, ABI, QEMU, or filesystem dependent, and the report parser treats missing pass lines or missing completion lines as failure.

## Test/Build Signals
Successful signals are a built `nolibc-test`, optional kernel image and `initramfs.cpio`, and a `run.out` summary reporting passed, skipped, and failed counts with `status: success` or `warning`.
