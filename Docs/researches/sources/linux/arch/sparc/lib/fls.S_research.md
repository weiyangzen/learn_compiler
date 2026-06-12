# Research: sources/linux/arch/sparc/lib/fls.S

## Purpose
Default SPARC `fls` implementation that runtime patching can replace on newer cores.

## Important APIs/Data Structures
- Visible entry points: `fls`
- These files also embed patch sections (`.popc_6insn_patch` or later runtime replacements) instead of only exposing a single hard-coded implementation.

## Control Flow
The function checks progressively smaller high-bit masks, left-shifts the value as it narrows the search, and adjusts the running bit position until the highest set bit position is known. Zero returns `0`.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`; patch integration depends on newer-core replacements elsewhere in the directory. Build-visible context: `lib-$(CONFIG_SPARC64) += fls.o`; `lib-$(CONFIG_SPARC64) += NG4fls.o`

## Integration Points
These are the architectural default bit-scan primitives that generic kernel code links against until a tuned replacement is patched in.

## Risks
The risk is mainly dual-path maintenance: the boot-time patched fast path must stay behaviorally identical to the default arithmetic implementation.

## Test/Build Signals
The source is 67 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
