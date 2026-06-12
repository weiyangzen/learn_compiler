# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/lse_atomics/elf_aux_info.inc

## Purpose
Provides the FreeBSD/OpenBSD AArch64 LSE atomics detector using `elf_aux_info`.

## Important APIs/Data Structures
Sets `__aarch64_have_lse_atomics` based on `HWCAP_ATOMICS` in the auxiliary vector hardware capability word.

## Control Flow
The fragment queries auxv through `elf_aux_info`, tests the atomics bit, and writes the hidden boolean.

## Dependencies
Depends on surrounding inclusion of `<sys/auxv.h>` and `aarch64/hwcap.inc`.

## Integration Points
Selected by `aarch64.c` for FreeBSD and OpenBSD AArch64 builds.

## Risks
Auxv query failure should not enable LSE. Header differences between BSDs can break compilation if guards drift.

## Test/Build Signals
Build on BSD sysroots and run on hardware with and without LSE atomics to verify the boolean.
