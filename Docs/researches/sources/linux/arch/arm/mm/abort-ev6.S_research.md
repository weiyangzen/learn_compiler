# Research: sources/linux/arch/arm/mm/abort-ev6.S

## Purpose
This file implements the ARMv6 early-abort path, including an optional workaround for ARM1136 erratum 326103 where faulty `SWP` handling can leave DFSR bit 11 unset.

## Important APIs/Data Structures
The exported symbol is `v6_early_abort`. Key interfaces are CP15 reads for FSR/FAR and processor ID, `teq_ldrd` for the false-write `LDRD` case, and the compile-time `CONFIG_ARM_ERRATA_326103` path that selectively inspects the faulting instruction.

## Control Flow
The normal path reads FSR/FAR, optionally enters the erratum block, matches ARM1136 by CPUID, rejects Java and Thumb states, clears FSR bit 11, reads and byte-swaps the instruction under `ARM_BE8`, skips `LDRD`, reconstructs the write bit from instruction bit 20, then disables user access and branches to `do_DataAbort`.

## Dependencies
It depends on linkage/assembler headers, `abort-macro.S`, CP15 system registers, `PSR_J_BIT`, `PSR_T_BIT`, and `do_DataAbort`.

## Integration Points
The object is selected by `CONFIG_CPU_ABRT_EV6`. Its erratum handling lines up with Kconfig-controlled ARM errata support, while still feeding the common ARM abort pipeline.

## Risks
Correctness depends on the CPUID filter and on the assumption that only the affected revision needs instruction-based reconstruction. The BE8 path is another subtle point: forgetting the `rev` would decode the wrong opcode on big-endian instruction fetches.

## Test/Build Signals
Build-time evidence is inclusion under `CONFIG_CPU_ABRT_EV6`, and conditional assembly when `CONFIG_ARM_ERRATA_326103` is set. Runtime testing should exercise ARM1136-class `SWP`/`LDRD` fault cases and confirm normalized FSR behavior.
