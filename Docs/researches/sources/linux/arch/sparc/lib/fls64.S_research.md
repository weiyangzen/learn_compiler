# Research: sources/linux/arch/sparc/lib/fls64.S

## Purpose
Default SPARC64 `__fls` implementation that runtime patching can replace on newer cores.

## Important APIs/Data Structures
- Visible entry points: `__fls`
- These files also embed patch sections (`.popc_6insn_patch` or later runtime replacements) instead of only exposing a single hard-coded implementation.

## Control Flow
The 64-bit version first decides whether the high or low 32-bit half is active, then repeats the same narrowing process at 16/8/4/2/1-bit granularity to produce a zero-based highest-set-bit index.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`; patch integration depends on newer-core replacements elsewhere in the directory. Build-visible context: `lib-$(CONFIG_SPARC64) += fls64.o`

## Integration Points
These are the architectural default bit-scan primitives that generic kernel code links against until a tuned replacement is patched in.

## Risks
The risk is mainly dual-path maintenance: the boot-time patched fast path must stay behaviorally identical to the default arithmetic implementation.

## Test/Build Signals
The source is 61 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
