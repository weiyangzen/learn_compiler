# Research: sources/linux/arch/sparc/lib/U1memcpy.S

## Purpose
UltraSPARC-I/II family memcpy engine with VIS block moves and many hand-coded alignment exits.

## Important APIs/Data Structures
- Public entry family: `memcpy`, `FUNC_NAME`, `U1_g1_1_fp`, `U1_g2_0_fp`, `U1_g2_8_fp`, `U1_gs_0_fp`, and additional helper labels in the same family.
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, explicit memory barriers.

## Control Flow
The implementation keeps a large table of helper labels for different alignment exits, then dispatches by size and alignment. Large copies use VIS block loads/stores and `faligndata`, while short copies stay in scalar integer code. The included wrapper files redefine the visible symbol name and the exception semantics.

## Dependencies
Key dependencies are `linux/export.h`, `linux/linkage.h`, `asm/visasm.h`, `asm/asi.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += U1memcpy.o U1copy_from_user.o U1copy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 686 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
