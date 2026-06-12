# Research: sources/linux/arch/mips/include/asm/mipsmtregs.h

## Purpose
This header defines CP0 register accessors, bitfields, and helper instructions for the MIPS MT architecture. It covers MVP/VPE/TC control registers and emits inline assembly wrappers for operations like `dvpe`, `evpe`, `dmt`, and `emt`.

## Important APIs/data structures
- CP0 read/write macros for MVP/VPE/TC registers in C and assembly.
- Bitfield macros for `MVPCONTROL_*`, `MVPCONF0_*`, `VPECONTROL_*`, `VPECONF*_*`, `TCSTATUS_*`, `TCBIND_*`, `TCHALT_H`.
- `core_nvpes()`: returns number of VPEs supported by a core.
- Inline assembly helpers `dvpe()`, `evpe()`, `dmt()`, `emt()`, `ehb()`, and macro infrastructure for unavailable assembler mnemonics.
- `EVPE_ENABLE` and `EMT_ENABLE` policy constants.

## Control flow
1. Callers read/write MT CP0 registers through the accessor macros.
2. Helper functions emit architecture-specific instructions, often bracketed by `.set` directives and `ehb`.
3. `dvpe()`/`dmt()` return previous state so higher-level code can restore with `evpe(previous)` or `emt(previous)`.
4. `core_nvpes()` reads `MVPConf0` if `cpu_has_mipsmt`, otherwise returns 1.

## Dependencies
- Includes `<asm/mipsregs.h>`.
- Uses instruction-emission helper macros such as `_ASM_MACRO_1R` and hazard helpers like `instruction_hazard()`.

## Integration points
- Low-level SMP/MT bring-up, VPE/TC scheduling, exception handling, and CPU state management on MIPS MT capable cores.

## Risks
- These helpers manipulate global execution enablement and threading state; incorrect use can stall or deschedule hardware threads.
- Assembly macro fallbacks are subtle and ISA-level dependent.
- C and assembly register encodings must remain consistent.

## Test/build signals
- Build signal is successful compilation on supported MIPS toolchains, including fallback macro paths.
- Runtime signals are correct VPE/TC control, stable thread enable/disable transitions, and accurate CP0 register access.
