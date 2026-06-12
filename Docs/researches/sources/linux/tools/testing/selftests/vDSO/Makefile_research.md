# Research: sources/linux/tools/testing/selftests/vDSO/Makefile

## Purpose
Builds vDSO selftests across supported architectures, including libc-linked tests, freestanding x86 standalone test, and architecture-specific Chacha helper linkage.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS` for gettimeofday, getcpu, ABI, correctness, getrandom, chacha, and x86 standalone variants. Sets `CFLAGS`, `LDLIBS += -lgcc_s`, `CFLAGS_NOLIBC`, and custom compile/link rules involving `parse_vdso.c`, `vgetrandom-chacha.S`, and `vdso_standalone_test_x86.c`.

## Control Flow
Includes architecture make support, lists generated programs, includes `../lib.mk`, then overrides or extends build rules for standalone/no-libc and chacha assembly tests. Architecture filters gate x86-only and 64-bit getrandom/chacha tests.

## Dependencies
Depends on selftests make infrastructure, compiler support for gnu99, architecture macros, libc or freestanding headers as appropriate, and architecture vDSO assembly include paths.

## Integration Points
Registers vDSO tests with kselftest and ensures the common parser is linked into each program that needs symbol lookup.

## Risks
Architecture-specific conditionals can silently omit tests. Freestanding builds are sensitive to compiler defaults and include paths. The chacha assembly wrapper depends on relative paths into architecture source trees.

## Test/Build Signals
Build outputs are the `TEST_GEN_PROGS`; successful selftest execution depends on `AT_SYSINFO_EHDR` and exported vDSO symbols at runtime.
