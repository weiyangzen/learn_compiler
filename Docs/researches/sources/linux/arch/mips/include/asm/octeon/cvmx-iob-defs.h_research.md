# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-iob-defs.h

## Purpose
Defines the register map for the Octeon IOB block, which arbitrates and accounts for traffic between packet, cache, FAU, and NCB-facing paths. The file is a pure hardware-contract header for credits, priorities, interrupts, and match/debug registers.

## Important APIs/Data Structures
- CSR macros include `CVMX_IOB_CTL_STATUS`, `CVMX_IOB_INT_ENB`, `CVMX_IOB_INT_SUM`, the priority counters such as `CVMX_IOB_DWB_PRI_CNT` and `CVMX_IOB_OUTB_REQ_PRI_CNT`, and a large set of credit registers such as `CVMX_IOB_TO_CMB_CREDITS` and `CVMX_IOB_TO_NCB_DID_*_CREDITS`.
- Debug and validation surfaces include `CVMX_IOB_PKT_ERR`, `CVMX_IOB_INB_*MATCH*`, and `CVMX_IOB_OUTB_*MATCH*` register families.
- Key unions mirror those CSR families: `cvmx_iob_ctl_status`, `cvmx_iob_int_enb`, `cvmx_iob_int_sum`, `cvmx_iob_pkt_err`, and many per-destination credit-count unions.

## Control Flow
The header contains no routines, so its control flow is driven entirely by consumers. Typical use is to program arbitration or credit state during initialization, enable interrupts, then periodically sample counters or error registers to understand traffic pressure and bus-path failures. The matching inbound/outbound compare registers suggest a diagnostic flow where software arms match criteria and then inspects triggered traffic.

## Dependencies
- Depends on the platform CSR address convention via `CVMX_ADD_IO_SEG`.
- Depends on 64-bit union layout stability and bitfield ordering to decode interrupt, credit, and priority state.
- No explicit include dependencies are present, so external code must provide the CSR read/write layer.

## Integration Points
- Sits underneath packet I/O, FAU, L2, and NCB clients because those blocks all contend through the IOB fabric.
- Useful to low-level diagnostics and performance tuning code that needs to understand backpressure or starvation in the interconnect.
- Interrupt and packet-error unions provide a contract for fault handlers.

## Risks
- Credit and arbitration registers are globally sensitive; wrong values can stall or starve unrelated subsystems while still looking like legal hardware programming.
- The many DID-specific credit registers make it easy to update the wrong destination bucket.
- Since this header is pure definitions, most errors surface only at runtime under traffic pressure.

## Test/Build Signals
- Build coverage comes from successful use of the macros and unions in platform code.
- Runtime signals include IOB interrupt activity, packet-error reporting, abnormal priority counters, or throughput collapse caused by bad credit configuration.
