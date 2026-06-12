# Research: sources/linux/arch/sparc/lib/NGmemcpy.S

## Purpose
Niagara-tuned sparc64 memcpy engine with block-initializing stores and `%asi` management.

## Important APIs/Data Structures
- Public entry family: `NGmemcpy`, `NG_ret_i2_plus_i4_plus_1`, `NG_ret_i2_plus_g1`, `NG_ret_i2_plus_g1_minus_8`, `NG_ret_i2_plus_g1_minus_16`, `NG_ret_i2_plus_g1_minus_24`, and additional helper labels in the same family.
- Important macro/data contracts: `FUNC_NAME`, `LOAD`/`STORE`, `PREAMBLE`, exception-return labels, and threshold constants where present.
- Implementation features visible in this source: ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves.

## Control Flow
The engine saves a register window, validates length, aligns the destination to 64-byte boundaries when possible, and then chooses between a block-copy path using block-init stores and smaller aligned or byte-copy tails. It also contains many tiny return helpers that restore `%asi` before leaving faulting user-copy variants.

## Dependencies
Key dependencies are `linux/linkage.h`, `asm/asi.h`, `asm/thread_info.h`. Several variants also depend on helper return stubs from `Memcpy_utils.S`, on `%asi` conventions for user-copy instantiations, and on VIS/FPU state-save macros when unaligned high-throughput paths are enabled. Build-visible context: `lib-$(CONFIG_SPARC64) += NGmemcpy.o NGcopy_from_user.o NGcopy_to_user.o`

## Integration Points
This file is the core implementation behind the CPU-family wrapper files (`*copy_from_user.S`, `*copy_to_user.S`) and the runtime text patchers that redirect generic symbols to the fastest implementation for the detected SPARC core.

## Risks
These files are hand-scheduled assembly and therefore sensitive to label naming, delay-slot placement, exception-fixup labels, and exact VIS/ASI sequencing. They are also explicitly `memcpy`-style routines, so overlap handling is delegated to separate `memmove` code.

## Test/Build Signals
The source is 516 lines long and exposes 20 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
