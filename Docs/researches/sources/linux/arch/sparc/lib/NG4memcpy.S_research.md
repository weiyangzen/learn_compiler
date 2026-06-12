# Research: sources/linux/arch/sparc/lib/NG4memcpy.S

## Purpose
Niagara-4/T4-era memcpy engine with explicit small/medium/large thresholds and optional VIS-assisted unaligned large copies.

## Important APIs/Data Structures
- Public entry family: `NG4memcpy`, `FUNC_NAME`
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves.

## Control Flow
The code first splits work into tiny, small, medium, and large ranges. Large aligned copies use strong prefetch plus block-init stores; large unaligned copies enter a VIS-assisted path that uses `alignaddr`/`faligndata`; smaller sizes drop to scalar word and byte loops. Return helper labels referenced from `Memcpy_utils.S` define the fault exit points.

## Dependencies
Key dependencies are `linux/linkage.h`, `asm/visasm.h`, `asm/asi.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += NG4memcpy.o NG4copy_from_user.o NG4copy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 386 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
