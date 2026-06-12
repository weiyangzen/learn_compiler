# Research: sources/linux/arch/mips/include/uapi/asm/types.h

## Purpose
Chooses which generic integer type model MIPS user space sees, preserving historic `int-l64` behavior for some ABIs while allowing opt-in sane LL64 types.

## Important APIs/Data Structures
The effective API is the conditional inclusion of either `asm-generic/int-l64.h` or `asm-generic/int-ll64.h`, keyed by `_MIPS_SZLONG` and `__SANE_USERSPACE_TYPES__`.

## Control Flow
For non-kernel consumers, the header picks one of two generic integer-model headers based on ABI width and an escape hatch macro intended for tools that need conventional LL64 types.

## Dependencies
Depends on MIPS ABI macros set by the toolchain and on the generic integer-model headers. It influences all downstream UAPI headers that rely on exact-width typedefs.

## Integration Points
Integrated at the base of the MIPS userspace header stack, affecting libc, perf tooling, tracing, and any user-space project that includes kernel UAPI types directly.

## Risks
Type-model selection is subtle and longstanding. Accidentally switching the default model would create widespread source and binary compatibility fallout across user-space tooling.

## Test/Build Signals
Build signal is successful compilation of UAPI consumers under different ABIs and with or without `__SANE_USERSPACE_TYPES__`. There is no standalone runtime logic here.
