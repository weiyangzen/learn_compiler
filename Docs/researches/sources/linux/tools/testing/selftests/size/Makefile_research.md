# Research: sources/linux/tools/testing/selftests/size/Makefile

## Purpose
This Makefile builds the minimal runtime memory size selftest.

## Important APIs/data structures
- Sets `CFLAGS := -static -ffreestanding -nostartfiles -s`.
- Declares `TEST_GEN_PROGS := get_size`.
- Includes `../lib.mk`.

## Control flow
The Makefile delegates build mechanics to `lib.mk` after forcing a static, freestanding, no-start-files build style for `get_size`.

## Dependencies
It depends on a toolchain capable of static freestanding linking and the common kselftest make rules.

## Integration points
It integrates `get_size` into the selftest build so the binary can measure system memory use with minimal self-perturbation.

## Risks
Some libc/toolchain combinations may not support the intended static freestanding link, especially because the C source deliberately avoids normal startup files.

## Test/build signals
Successful build emits a stripped `get_size` binary. Runtime signal is TAP output from the binary reporting total, free, buffer, and in-use memory.
