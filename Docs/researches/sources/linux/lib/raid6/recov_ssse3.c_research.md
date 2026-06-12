# Research: sources/linux/lib/raid6/recov_ssse3.c

## Purpose
This file implements an x86 SSSE3 RAID6 recovery backend for reconstructing either two failed data blocks or one failed data block plus P parity. It is performance-oriented recovery code that uses `pshufb`-based vector table lookups over GF(2^8) and registers itself as a `struct raid6_recov_calls` implementation named `ssse3x2` on x86_64 or `ssse3x1` on 32-bit x86.

## Important APIs/Data Structures
The exported integration object is `raid6_recov_ssse3`, with `.data2`, `.datap`, `.valid`, `.name`, and `.priority`. The implementation relies on the global RAID6 tables `raid6_vgfmul`, `raid6_gfexi`, `raid6_gfinv`, and `raid6_gfexp`, plus `raid6_call.gen_syndrome()` and `raid6_get_zero_page()`. Local aligned constants such as `x0f` mask vector nibbles for SSSE3 shuffle-table multiplication.

## Control Flow
`raid6_has_ssse3()` gates the backend on XMM, SSE2, and SSSE3 CPU features. `raid6_2data_recov_ssse3()` temporarily replaces failed data pointers with the zero page, points P/Q slots at the failed buffers as delta scratch, invokes the selected syndrome generator, restores the pointer table, selects GF multiplication tables for the failure pair, then loops over `bytes` with 16-byte or 32-byte vector chunks to compute both missing data pages. `raid6_datap_recov_ssse3()` follows the same pattern for data-plus-P recovery, using the dead data page as delta-Q scratch and then fixing P from Q-derived data.

## Dependencies
The file depends on `<linux/raid/pq.h>` for RAID6 interfaces and tables, `x86.h` for CPU feature checks and FPU wrappers, and x86 inline assembly. Kernel builds require safe FPU section management through `kernel_fpu_begin()` and `kernel_fpu_end()`.

## Integration Points
The object `raid6_recov_ssse3` is consumed by the RAID6 recovery algorithm list. It is only useful when paired with an active `raid6_call.gen_syndrome` provider because recovery begins by recomputing parity deltas with the current syndrome generator.

## Risks
The assembly assumes aligned vector loads/stores and byte counts suitable for the RAID6 page/block sizing used by callers. Pointer-table mutation must be restored exactly or later RAID operations will see corrupted P/Q/data pointers. The 32-bit and 64-bit assembly paths differ in unroll width and register use, so fixes must be checked on both configurations. Because this is FPU/vector code in kernel context, missing begin/end wrappers would corrupt task FPU state.

## Test/Build Signals
The userspace RAID6 test harness in `sources/linux/lib/raid6/test/test.c` exercises recovery algorithms across all disk-failure pairs when built on x86 with `recov_ssse3.o` included by the test Makefile. Build coverage depends on x86 feature macros and assembler support for SSSE3 instructions.

