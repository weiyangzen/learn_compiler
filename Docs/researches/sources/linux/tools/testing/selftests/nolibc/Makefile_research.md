# Research: sources/linux/tools/testing/selftests/nolibc/Makefile

## Purpose
This makefile builds the nolibc selftest binaries `nolibc-test` and `libc-test` under the kernel selftests framework. It provides a normal libc-linked comparison binary and a static no-libc binary using tools/include/nolibc.

## Important APIs/Data Structures
Important variables and targets include `TEST_GEN_PROGS := nolibc-test libc-test`, `cc-option`, `CFLAGS_NOLIBC_TEST` from `Makefile.include`, `NOLIBC_TEST_SOURCES`, `$(OUTPUT)/nolibc-test`, `$(OUTPUT)/libc-test`, and `help`.

## Control Flow
The file includes `../lib.mk` and `scripts/Makefile.compiler`, defines a wrapper `cc-option`, then includes `Makefile.include`. The nolibc target overrides CFLAGS to use `-nostdlib -nostdinc -static`, includes nolibc and UAPI headers, uses optional nolibc test flags, sets `LDLIBS` to `-lgcc` unless LLVM is used, and depends on generated headers. The libc target links the same sources normally. `help` delegates to `Makefile.nolibc help`.

## Dependencies
Requires the selftests make framework, kernel compiler helper makefile, generated headers target, nolibc headers under `tools/include/nolibc`, UAPI headers under `usr/include`, and test sources listed by `Makefile.include`.

## Integration Points
This is the standard selftests/nolibc entry point for `make kselftest` style builds. It shares flags and source lists with `Makefile.include` and exposes additional custom-test instructions through `Makefile.nolibc`.

## Risks
The nolibc binary uses strict compile/link settings; missing UAPI headers, compiler support, or libgcc assumptions can break builds. The `LDLIBS` conditional differs for LLVM vs GCC. Since target CFLAGS are fully assigned, parent CFLAGS may not propagate except through `CFLAGS_NOLIBC_TEST`.

## Test/Build Signals
Successful build produces `$(OUTPUT)/nolibc-test` and `$(OUTPUT)/libc-test`. The `help` target prints custom nolibc testsuite targets.
