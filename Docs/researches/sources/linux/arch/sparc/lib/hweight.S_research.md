# Research: sources/linux/arch/sparc/lib/hweight.S

## Purpose
Population-count wrappers that default to software helpers but embed patchable `popc` fast paths.

## Important APIs/Data Structures
- Exported APIs: `__arch_hweight8`, `__arch_hweight16`, `__arch_hweight32`, and `__arch_hweight64`.
- The `.popc_3insn_patch` sections are data/code structures that describe replacement instruction sequences.

## Control Flow
Each public entry initially jumps to the software helper of the corresponding width. Beside each function, a small patch section records a short `popc`-based replacement sequence. A separate boot-time patcher can rewrite the function body to use `popc` directly on capable CPUs.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h` and the external software hweight helpers (`__sw_hweight*`). Build-visible context: `lib-$(CONFIG_SPARC64) += mcount.o ipcsum.o hweight.o ffs.o`

## Integration Points
These wrappers bridge portable software bitcount helpers and optional CPU feature patching in the SPARC boot path.

## Risks
Two implementations must stay behaviorally identical: the default jump-to-software path and the post-patch `popc` path.

## Test/Build Signals
The source is 57 lines long and exposes 4 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
