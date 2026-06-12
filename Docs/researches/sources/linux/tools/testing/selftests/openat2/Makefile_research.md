# Research: sources/linux/tools/testing/selftests/openat2/Makefile

## Purpose
Builds the openat2 selftest programs with sanitizer coverage and shared helper code.

## Important APIs/Data Structures
Declares `TEST_GEN_PROGS := openat2_test resolve_test rename_attack_test`, `LOCAL_HDRS += helpers.h`, and links each generated program with `helpers.c`. Adds `-Wall -O2 -g -fsanitize=address -fsanitize=undefined`, plus `-static-libasan` for non-LLVM builds.

## Control Flow
The kselftest `lib.mk` rules build all test programs. The explicit `$(TEST_GEN_PROGS): helpers.c` dependency ensures the helper implementation is compiled into each binary.

## Dependencies
Depends on the kselftest build framework, C compiler sanitizer support, `helpers.c`, `helpers.h`, and runtime sanitizer libraries.

## Integration Points
Connects the three openat2 test binaries to the generic selftest build and run infrastructure.

## Risks
Static ASan handling differs between GCC and clang, reflected by the `LLVM` conditional. Sanitizers may expose environment-specific issues or require compatible runtime support.

## Test/Build Signals
Build success produces `openat2_test`, `resolve_test`, and `rename_attack_test`. Runtime pass/fail output is emitted by each program through kselftest TAP helpers.
