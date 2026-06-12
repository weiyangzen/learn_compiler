# Research: sources/linux/arch/sparc/lib/NG4fls.S

## Purpose
T4/Niagara-4 optimized `fls` / `__fls` implementation that uses the architecture's leading-zero-count instruction encoding directly.

## Important APIs/Data Structures
- Exported/visible entries: `NG4fls` and `__NG4fls`.
- The key operation is the inline `lzcnt` instruction emitted through `.word 0x85b002e8`.

## Control Flow
The `fls` entry runs `lzcnt` on the input and subtracts the count from `64`. `__NG4fls` first checks for zero, then uses the same `lzcnt` result to compute a zero-based bit index.

## Dependencies
Dependencies are `linux/linkage.h`; integration also depends on a patch routine (`niagara4_patch_fls`) in a separate file. Build-visible context: `lib-$(CONFIG_SPARC64) += NG4fls.o`

## Integration Points
This is not the default exported `fls` implementation by itself; instead it is a tuned replacement that runtime patching can install on CPUs that support the `lzcnt` encoding.

## Risks
The main risk is architectural availability: the raw opcode must only run on cores that implement it, hence the separate runtime patching layer.

## Test/Build Signals
The source is 30 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
