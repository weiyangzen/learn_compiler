# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/copyuser_power7.S

## Purpose
Contains Power7-optimized copy-to/from-user routines, including scalar and VMX variants, for validation outside the kernel.

## Important APIs/Data Structures
Exports `__copy_tofrom_user_power7` and `__copy_tofrom_user_power7_vmx`, defines endian-aware vector permute macros, and uses kernel-style exception fixups.

## Control Flow
The routines choose optimized alignment and vectorized copy paths, then handle tails and faults according to copy-user semantics.

## Dependencies
Depends on `linux/export.h`, `asm/ppc_asm.h`, Altivec-capable assembler flags, and the Makefile selecting `COPY_LOOP` and `VMX_TEST`.

## Integration Points
Built into `copyuser_p7` and `copyuser_p7_vmx` validator binaries.

## Risks
Requires CPU/toolchain support for the vector instructions under test. VMX state management must match the stubs and harness expectations.

## Test/Build Signals
Build success emits Power7 copyuser targets. Runtime success means validators found no byte, redzone, or return-value mismatches.
