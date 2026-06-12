# Research: sources/linux/arch/powerpc/lib/ldstfp.S

## Purpose
This file provides floating-point, Altivec/VMX, and VSX load/store helpers used by PowerPC instruction emulation and single-step emulation code.

## Important APIs/Data Structures
Important entry points are `get_fpr`, `put_fpr`, `get_vr`, `put_vr`, `get_vsr`, `put_vsr`, `load_vsrn`, `store_vsrn`, `conv_sp_to_dp`, and `conv_dp_to_sp`. The critical data structure is the register state addressed indirectly by register number, with MSR bits controlling temporary access to FP/VMX/VSX state.

## Control Flow
`get_*` and `put_*` routines temporarily enable the relevant execution facility in MSR, use a computed-branch table to select the numbered register, perform the load/store or register move, then restore MSR state. `load_vsrn` and `store_vsrn` save LR and temporary VSX state on the stack, optionally swap doublewords for little-endian layouts, and call `put_vsr`/`get_vsr` as helpers. The conversion routines preserve `fr0` around single/double precision format conversion.

## Dependencies
It depends on PowerPC MSR semantics, FP/Altivec/VSX opcode support, ABI stack offsets, and config symbols `CONFIG_ALTIVEC` and `CONFIG_VSX`.

## Integration Points
The makefile includes this object only when `CONFIG_PPC_FPU` is enabled. It is part of the architecture emulation infrastructure rather than the general libc-style memory library.

## Risks
These routines directly manipulate privileged execution-state bits. Failing to restore MSR or scratch register state would leak facility enablement across unrelated execution paths.

## Test/Build Signals
Build inclusion is explicitly gated by `CONFIG_PPC_FPU`. The file's comments state it is for instruction emulation, which is the main runtime validation context.
