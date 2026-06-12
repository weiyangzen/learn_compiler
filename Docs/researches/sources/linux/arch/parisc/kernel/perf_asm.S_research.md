# Research: sources/linux/arch/parisc/kernel/perf_asm.S

## Purpose
`perf_asm.S` is the lowest-level hardware access layer for the legacy PA-RISC intrigue performance counter driver. It knows how to toggle the performance-monitor coprocessor and how to shift data into and out of remote diagnose registers (RDRs) for both PCX-W and PCX-U style interfaces.

## Important APIs/Data Structures
The exported entry points are `perf_intrigue_enable_perf_counters`, `perf_intrigue_disable_perf_counters`, `perf_rdr_shift_in_W`, `perf_rdr_shift_out_W`, `perf_rdr_shift_in_U`, and `perf_rdr_shift_out_U`. The file's "data structures" are really encoded instruction macros: `MTDIAG_*`, `MFDIAG_*`, `STDIAG`, `SFDIAG`, and the `DR2_SLOW_RET` bit constant. Each shift routine implements a branch table of eight-instruction sequences keyed by RDR number, reflecting hardware-specific timing and sequencing requirements.

## Control Flow
The enable/disable routines briefly set the performance-monitor bit in the CPU control register, issue `pmenb` or `pmdis`, insert the required completion instructions, and then restore the control register. The shift-in routines first set the `DR2_SLOW_RET` diagnostic bit as required by the ERS, compute a shift amount from the RDR width, branch into an RDR-specific micro-sequence, and return the staged 64-bit chunk. Some narrow registers are immediately shifted back out after reading to preserve problematic state, notably around RDR10-style concerns documented in comments. The shift-out routines load the staging register, branch to the RDR-specific write sequence, and emit the necessary `sync`/`ssm`/`STDIAG` patterns. Separate W and U implementations exist because the two hardware families differ in RDR numbering, sequencing, and side effects.

## Dependencies
The file depends on PA-RISC assembly support macros and on very specific diagnose-register semantics documented in processor ERS material. It is tightly coupled to `perf.c`, which provides the width tables, chooses which routine family to call, and assembles multiword logical registers from these 64-bit chunks.

## Integration Points
`perf.c` is the direct consumer of every symbol in this file. The enable/disable routines gate global counter operation, while the shift-in/out routines are the only path by which `perf.c` can read, clear, and rewrite the RDR images selected from `perf_images.h`. Because the routines encode hardware branch tables rather than generic loops, their integration contract is essentially "RDR numbers and widths must match exactly."

## Risks
This file is extremely hardware-specific and timing-sensitive. Small sequencing changes, register misuse, or incorrect branch-table alignment can break the counter interface silently or hang the processor. The comments already document special handling like `DR2_SLOW_RET`; that is a signal that much of the behavior is errata-driven. Since C code only sees opaque functions, many classes of breakage would appear as nonsense counter values rather than obvious faults.

## Test/Build Signals
The first build signal is successful assembly and linkage of all exported symbols against `perf.c`. Runtime signals are indirect: the legacy perf driver must be able to program images, start counting, stop counting, and recover sane values without wedging the CPU. Coverage across both PCX-U and PCX-W class processors matters because each uses a separate branch-table implementation.
