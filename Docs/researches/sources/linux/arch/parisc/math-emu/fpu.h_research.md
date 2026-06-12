# Research: sources/linux/arch/parisc/math-emu/fpu.h

## Purpose
Defines PA-RISC FPU capability flags, emulation metadata offsets, and platform-key helpers used by the floating-point emulation dispatcher.

## Important APIs/Data Structures
Important constants: `PA83_FPU_FLAG`, `PA89_FPU_FLAG`, `PA2_0_FPU_FLAG`, `TIMEX_EXTEN_FLAG`, `ROLEX_EXTEN_FLAG`, `COPR_FP`, `SFU_MPY_DIVIDE`, `EM_FPU_TYPE_OFFSET`, and `EMULATION_VERSION`.
Platform differentiation helpers: `ROLEX_POTENTIAL_KEY_FLAGS` and `TIMEX_POTENTIAL_KEY_FLAGS`.

## Control Flow
This is a constants-only header. Runtime code such as `parisc_linux_get_fpu_type()` and the instruction decoders read these definitions to decide which instructions or subops are legal for the current processor generation.

## Dependencies
No direct includes in this file, but some constants reference external PDC model key macros that must be visible from the broader build context.

## Integration Points
`fpudispatch.c` consumes `EM_FPU_TYPE_OFFSET`, `EMULATION_VERSION`, and the FPU-type flags when constructing emulated state and selecting PA1.1 vs PA2.0 decode behavior. The values also document how the math-emulation register block stores synthetic capability state.

## Risks
These are low-level ABI-like constants. A wrong offset or flag value would misclassify processor features and cause the dispatcher to accept illegal instructions, reject legal ones, or write capability state into the wrong emulation register slot.

## Test/Build Signals
Build signal: the dispatcher and math-emulation code compile with the expected macros in scope.
Behavioral signals: correct emulation behavior across PCX-S, PCX-T, and PA2.0 class CPUs, plus correct `COPR,0,0` emulation version reporting.
