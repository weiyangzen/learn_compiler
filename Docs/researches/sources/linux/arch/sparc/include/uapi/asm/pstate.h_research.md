# Research: sources/linux/arch/sparc/include/uapi/asm/pstate.h

## Purpose
Defines SPARC V9 `PSTATE`, `TSTATE`, `FPRS`, version-register, and cryptographic feature-register bit assignments.

## Important APIs/Data Structures
- `PSTATE_*` masks describe privilege, interrupt, endian, memory-ordering, and FPU-enable state.
- `TSTATE_*` masks describe trap-level saved processor state, including ICC/XCC, ASI, PIL, and CWP fields.
- `FPRS_*`, `VERS_*`, and `CFR_*` export floating-point, version, and crypto capability bits.

## Control Flow
Declarative only. Callers use these masks when saving/restoring trap state, decoding CPU version information, or checking ISA features.

## Dependencies
Depends on `<linux/const.h>` for `_AC()` constant typing.

## Integration Points
Referenced by VIS handling, trap assembly, compatibility conversion, ptrace layouts, and low-level processor feature code across the SPARC64 port.

## Risks
These are hardware-defined bit layouts with some intentional aliasing, such as `PSTATE_IG` and `PSTATE_MCDE`. Callers must know which CPU generations make a given interpretation valid.

## Test/Build Signals
Build signal is successful assembly/C compilation of low-level SPARC64 code using these masks.
