# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-fpa-defs.h

## Purpose
This header defines the CSR address map and register layouts for the Octeon Free Pool Allocator. It is the low-level description layer used to configure pools, thresholds, interrupts, marks, and error/status reporting.

## Important APIs/Data Structures
- Address macros include `CVMX_FPA_CTL_STATUS`, `CVMX_FPA_INT_*`, `CVMX_FPA_FPF*_*`, `CVMX_FPA_POOLX_*`, `CVMX_FPA_QUEX_*`, `CVMX_FPA_PACKET_THRESHOLD`, and `CVMX_FPA_WQE_THRESHOLD`.
- Unions `cvmx_fpa_*` mirror those CSRs, including control/status, interrupt enable/summary, pool bounds, queue availability/page indexes, threshold values, and error status.
- `CVMX_FPA_CLK_COUNT` is a separate related clock counter CSR.

## Control Flow
There is no active control flow in this file. Consumers read and write the described CSRs to initialize the allocator, set thresholds, inspect queue state, and respond to interrupts or address-range faults.

## Dependencies
- Requires `CVMX_ADD_IO_SEG(...)`.
- Bitfield layouts depend on `__BIG_ENDIAN_BITFIELD`.
- This header is the structural dependency for higher-level allocator code in `cvmx-fpa.h`.

## Integration Points
- `cvmx-fpa.h` uses `cvmx_fpa_ctl_status` and the mark/threshold registers during enablement and pool management.
- Interrupt and diagnostic code consumes `INT_ENB`, `INT_SUM`, `ADDR_RANGE_ERROR`, and queue/pool status registers.
- Pool provisioning code can use `POOLX_START_ADDR`, `POOLX_END_ADDR`, and `POOLX_THRESHOLD`.

## Risks
- The file exposes several similar register families (`FPF*`, `POOLX_*`, `QUEX_*`), making index or family mixups easy in caller code.
- Wrong threshold or address-range programming can cause allocator instability without any local compile-time warning.
- Since the header is model-raw, callers must ensure the expected pool and queue counts match the target chip.

## Test/Build Signals
- Build signal is successful compilation in FPA consumers.
- Runtime validation includes correct FPA enablement, sensible queue-availability counters, interrupt signaling at configured thresholds, and absence of address-range errors.
