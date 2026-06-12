# Research: sources/linux/arch/sparc/lib/GENmemcpy.S

## Purpose
Generic sparc64 fallback memcpy engine.

## Important APIs/Data Structures
- Public entry family: `GENmemcpy`, `GEN_retl_o4_1`, `GEN_retl_g1_8`, `GEN_retl_o2_4`, `GEN_retl_o2_1`, `FUNC_NAME`
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: mostly straight-line integer/memory operations.

## Control Flow
The body checks for oversized lengths, handles `len == 0`, uses a tiny-word path for `len <= 16`, switches to aligned 8-byte transfers when source and destination alignment matches, and finally falls back to byte copies for the misaligned tail. The same body is parameterized so wrappers can redefine loads, stores, exception fixups, and return values.

## Dependencies
Key dependencies are `linux/linkage.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += GENmemcpy.o GENcopy_from_user.o GENcopy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 142 lines long and exposes 5 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
