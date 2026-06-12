# Research: sources/linux/arch/sparc/lib/M7memcpy.S

## Purpose
SPARC M7/T7 memcpy engine tuned around short/medium/large thresholds and BIS store pipelines.

## Important APIs/Data Structures
- Public entry family: `M7memcpy`
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves.

## Control Flow
The file's own prologue comment documents the algorithm: tiny copies use byte stores, mid-sized copies use aligned word/longword paths, and large copies align the destination to 64 bytes before using BIS-driven pipelines or VIS/faligndata loops depending on source alignment. The many size constants (`SHORTCOPY`, `SMALL_MAX`, `MED_MAX`, `ST_CHUNK`) are the main policy knobs.

## Dependencies
Key dependencies are `asm/visasm.h`, `asm/asi.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += M7memcpy.o M7copy_from_user.o M7copy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 923 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
