# Research: sources/linux/arch/sparc/lib/ffs.S

## Purpose
Default SPARC `ffs` / `__ffs` implementation with an optional patchable `popc` fast path.

## Important APIs/Data Structures
- Visible entry points: `__ffs`, `ffs`
- These files also embed patch sections (`.popc_6insn_patch` or later runtime replacements) instead of only exposing a single hard-coded implementation.

## Control Flow
The default code walks the word in progressively smaller chunks to find the first set bit, returning `0` for an all-zero input in `ffs` and a zero-based index in `__ffs`. A neighboring patch section contains a shorter `popc`-based implementation that can be installed later.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`; patch integration depends on newer-core replacements elsewhere in the directory. Build-visible context: `lib-$(CONFIG_SPARC64) += mcount.o ipcsum.o hweight.o ffs.o`

## Integration Points
These are the architectural default bit-scan primitives that generic kernel code links against until a tuned replacement is patched in.

## Risks
The risk is mainly dual-path maintenance: the boot-time patched fast path must stay behaviorally identical to the default arithmetic implementation.

## Test/Build Signals
The source is 88 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
