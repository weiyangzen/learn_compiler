# Research: sources/linux/arch/arm/mach-sa1100/sleep.S

## Purpose
This assembly file is the final low-level SA1100 suspend sequence that actually pushes the CPU and SDRAM controller into sleep. It performs cacheline-sensitive register programming that cannot safely be expressed in ordinary C once SDRAM refresh is being manipulated.

## Important APIs/Data Structures
The exported entry point is `sa1100_finish_suspend`. Important register groups are `MDREFR`, `MSC0/1/2`, `MDCNFG`, `PMCR`, and `PPCR`, along with bitfield helpers from `SA-1100.h` such as `FMsk(MSC_RT)` and `MDREFR_SLFRSH`.

## Control Flow
The routine disables clock switching, adjusts memory timing, lowers PLL speed, preloads delay code into I-cache, then executes a tightly packed sequence that clears memory-controller timing fields, reduces refresh behavior, enters self-refresh, disables DRAM banks, and finally sets the force-sleep bit. Once that bit is set, execution loops forever waiting for hardware sleep rather than returning normally.

## Dependencies
It depends on the C suspend path in `pm.c` to have saved state and installed a resume vector, and on `hardware.h` plus `SA-1100.h` to give assembly-visible register addresses and bit masks. The correctness of the sequence is also tied to SA1110 SDRAM-controller errata.

## Integration Points
This is the assembly back end for `cpu_suspend(..., sa1100_finish_suspend)` in `pm.c`. Any future change to saved registers, memory-controller policy, or CPU clock behavior has to stay aligned with this sequence.

## Risks
This is one of the highest-risk files in the subset because it directly manipulates PLL and SDRAM refresh semantics in a cacheline-sized critical region. Small ordering changes can turn into non-resume hangs that are difficult to debug without board-level instrumentation.

## Test/Build Signals
Build signals include successful assembly with the shared bitfield macros available in assembly context. Runtime validation is binary: systems either suspend and resume reliably or hang deep in low-power entry.
