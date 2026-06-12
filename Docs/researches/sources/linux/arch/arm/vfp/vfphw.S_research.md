# Research: sources/linux/arch/arm/vfp/vfphw.S

## Purpose
This assembly file provides the low-level hardware accessors for ARM VFP state management. It saves/restores the architectural VFP context and reads/writes individual single- and double-precision registers for the software emulator and context-switch code.

## Important APIs/data structures
- State transfer entry points:
  - `vfp_load_state`
  - `vfp_save_state`
- Register access entry points:
  - `vfp_get_float`, `vfp_put_float`
  - `vfp_get_double`, `vfp_put_double`
- Uses VFP macros such as `VFPFLDMIA`, `VFPFSTMIA`, `VFPFMRX`, and `VFPFMXR`.
- Works with the in-memory layout containing `FPEXC`, `FPSCR`, `FPINST`, `FPINST2`, and register banks.

## Control flow
- `vfp_load_state` restores saved vector registers first while `FPEXC` is in a safe state, then conditionally restores `FPINST` and `FPINST2` if exception bits indicate they are valid, and finally restores `FPSCR`.
- `vfp_save_state` saves vector registers, snapshots `FPSCR`, conditionally reads `FPINST`/`FPINST2`, and stores the control block back to memory.
- `vfp_get_float` and `vfp_put_float` use a computed branch table to move one selected `sN` register to or from `r0`.
- `vfp_get_double` and `vfp_put_double` do the same for `dN` registers, with optional VFPv3 support for `d16-d31`; the get path also provides a synthetic zero register for compare-with-zero instructions.

## Dependencies
- ARM assembler support and VFP macros from `<asm/vfpmacros.h>`.
- Layout definitions from `<asm/asm-offsets.h>`.
- `CONFIG_VFPv3` and `CONFIG_THUMB2_KERNEL` influence emitted code.

## Integration points
- Called by `vfpmodule.c` for lazy context switching, suspend/resume, and signal save/restore.
- Called by `vfpsingle.c` and `vfpdouble.c` to fetch and update operand/result registers.

## Risks
- This code defines the ABI between in-memory VFP state and hardware registers; any layout mismatch corrupts floating-point state.
- The computed-branch register accessors are efficient but brittle if register numbering conventions change.

## Test/build signals
- Assembly and link success against the C prototypes in `vfp.h`.
- Runtime signals include correct preservation of FP state across task switches, signals, CPU PM, and exception emulation.
