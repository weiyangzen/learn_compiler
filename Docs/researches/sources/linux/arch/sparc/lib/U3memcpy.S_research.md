# Research: sources/linux/arch/sparc/lib/U3memcpy.S

## Purpose
UltraSPARC-III ('cheetah') memcpy engine with VIS half-register usage and several large-copy paths.

## Important APIs/Data Structures
- Public entry family: `U3memcpy`, `U3_retl_o2_plus_g2_plus_g1_plus_1_fp`, `U3_retl_o2_plus_g2_fp`, `U3_retl_o2_plus_g2_plus_8_fp`, `U3_retl_o2`, `U3_retl_o2_plus_1`, and additional helper labels in the same family.
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves.

## Control Flow
The code checks range, handles short copies first, then enters VIS-assisted large-copy code once the transfer is big enough. It aligns the destination to 64 bytes, uses only the low half of the FPU register file, carefully avoids prefetching past the end, and has dedicated helper labels for aligned and unaligned tails.

## Dependencies
Key dependencies are `linux/linkage.h`, `asm/visasm.h`, `asm/asi.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += U3memcpy.o U3copy_from_user.o U3copy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 520 lines long and exposes 20 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
