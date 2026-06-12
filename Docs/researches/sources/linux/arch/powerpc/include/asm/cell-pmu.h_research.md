# Research: sources/linux/arch/powerpc/include/asm/cell-pmu.h

## Purpose
Defines the minimal architectural constants for the Cell Broadband Engine PMU: counter count, counter width mode encoding, trace-buffer status, and symbolic PMU register names.

## Important APIs/data structures
`NR_PHYS_CTRS` and `NR_CTRS` describe the hardware's four physical counters and the split 16-bit view. `CBE_PM_16BIT_CTR(ctr)` encodes per-counter width selection into the PMU control register. `enum pm_reg_name` names the PMU register slots used by Cell PMU code.

## Control flow
There is no executable logic beyond macro expansion. Runtime code includes this header to compute control-register bit positions and to index PMU register accesses consistently.

## Dependencies
This header is self-contained and only depends on normal C preprocessor usage.

## Integration points
Included by `cell-regs.h` and by Cell-specific PMU implementation code that programs `pm_control`, `trace_address`, and related PMU registers.

## Risks
The register enum is positional rather than address-bearing, so any mismatch with implementation-side lookup tables would silently misprogram PMU state. The counter-width macro assumes the hardware numbering convention embedded in `NR_PHYS_CTRS`.

## Test/build signals
Build coverage is mainly successful inclusion by Cell PMU users. Functional confidence comes from PMU event counting and trace-buffer handling on Cell targets.
