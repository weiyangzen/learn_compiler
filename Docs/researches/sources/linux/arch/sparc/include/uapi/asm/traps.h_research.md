# Research: sources/linux/arch/sparc/include/uapi/asm/traps.h

## Purpose
Exports SPARC trap numbers, trap-table patching instruction encodings, and helper predicates for classifying traps.

## Important APIs/Data Structures
- Instruction-encoding macros such as `SPARC_MOV_CONST_L3()`, `SPARC_BRANCH()`, `SPARC_RD_PSR_L0`, `SPARC_RD_WIM_L3`, and `SPARC_NOP` support trap-table patching.
- Trap constants cover hardware traps (`SP_TRAP_TFLT`..`SP_TRAP_IMM`), software traps (`SP_TRAP_SUNOS`..`SP_TRAP_LINUX`), and PROM breakpoints.
- Compatibility aliases `ST_*` and predicates `BAD_TRAP_P()`, `HW_TRAP_P()`, `SW_TRAP_P()`, and `SCALL_TRAP_P()` classify trap types.

## Control Flow
Low-level trap code uses the numeric constants and classification predicates to route events. Boot-time trap-table patching code can also synthesize instructions using the provided macros.

## Dependencies
Self-contained macro header.

## Integration Points
Consumed by SPARC trap/entry assembly, compatibility layers, and debugging infrastructure.

## Risks
Trap numbers and instruction encodings are architecture-defined. The `SPARC_BRANCH()` comment explicitly warns it assumes forward location ordering, so misuse outside trap-vector patching is dangerous.

## Test/Build Signals
Build signal is successful assembly/C compilation of trap logic. Runtime validation is correct trap dispatch and syscall-trap classification.
