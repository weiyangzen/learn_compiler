# Research: sources/linux/arch/sparc/lib/NG2memcpy.S

## Purpose
Niagara-2 tuned memcpy engine that adds VIS/faligndata handling for harder alignment cases.

## Important APIs/Data Structures
- Public entry family: `NG2memcpy`, `NG2_retl_o2`, `NG2_retl_o2_plus_1`, `NG2_retl_o2_plus_4`, `NG2_retl_o2_plus_8`, `NG2_retl_o2_plus_o4_plus_1`, and additional helper labels in the same family.
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers.

## Control Flow
After size and alignment screening, the function separates small copies from larger paths, uses block/VIS helpers for medium and large aligned transfers, and relies on `faligndata` plus helper return labels for unaligned or faulting cases. The internal helper symbols show that restoring VIS state and `%asi` is part of the control-flow contract.

## Dependencies
Key dependencies are `linux/linkage.h`, `asm/visasm.h`, `asm/asi.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += NG2memcpy.o NG2copy_from_user.o NG2copy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 594 lines long and exposes 15 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
