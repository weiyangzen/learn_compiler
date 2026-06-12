# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-ipd-defs.h

## Purpose
Defines the CSR address map and union layouts for the Octeon Input Packet Data block. This is the raw programming contract for packet buffer sizing, backpressure, RED, queueing, pointer FIFOs, interrupts, and packet/WQE bookkeeping.

## Important APIs/Data Structures
- Core configuration macros include `CVMX_IPD_1ST_MBUFF_SKIP`, `CVMX_IPD_NOT_1ST_MBUFF_SKIP`, `CVMX_IPD_PACKET_MBUFF_SIZE`, `CVMX_IPD_WQE_FPA_QUEUE`, and `CVMX_IPD_CTL_STATUS`.
- Pointer-management and shutdown-sensitive registers include `CVMX_IPD_PTR_COUNT`, `CVMX_IPD_PWP_PTR_FIFO_CTL`, `CVMX_IPD_PRC_PORT_PTR_FIFO_CTL`, `CVMX_IPD_PRC_HOLD_PTR_FIFO_CTL`, `CVMX_IPD_PKT_PTR_VALID`, and `CVMX_IPD_WQE_PTR_VALID`.
- Congestion and QoS surfaces include `CVMX_IPD_PORTX_BP_PAGE_CNT*`, `CVMX_IPD_RED_PORT_ENABLE*`, `CVMX_IPD_RED_QUEX_PARAM`, `CVMX_IPD_QOSX_RED_MARKS`, `CVMX_IPD_BPIDX_MBUF_TH`, and related unions.
- Central unions include `cvmx_ipd_ctl_status`, `cvmx_ipd_ptr_count`, `cvmx_ipd_int_enb`, `cvmx_ipd_int_sum`, `cvmx_ipd_packet_mbuff_size`, and the many per-port or per-queue counter views.

## Control Flow
The header itself is declarative, but the register families imply a clear operational flow. Initialization code sets skip sizes, buffer sizes, WQE pool selection, and control bits; normal operation monitors interrupt, QoS, and backpressure registers; teardown or reset code inspects pointer-count and pointer-valid registers to drain residual packet and WQE state safely. The repeated port, queue, and BPID indexed macros show that IPD control is distributed across many logical traffic buckets rather than a single global knob.

## Dependencies
- Relies on `CVMX_ADD_IO_SEG` and stable 64-bit bitfield semantics.
- Exposes unions that are consumed directly by `cvmx-ipd.h` inline helpers and by other packet-I/O code.
- Has no direct include dependencies, so it assumes the surrounding include stack already provides CSR read/write primitives and basic types.

## Integration Points
- This is the hardware-definition layer below `cvmx-ipd.h`.
- Used by helper code that configures RED, packet buffering, and backpressure for all packet interfaces.
- Pointer and interrupt unions are especially important to shutdown, recovery, and diagnostics paths.

## Risks
- IPD state spans packet buffers, WQEs, and multiple FIFO types; writing the wrong register can corrupt ownership or flow control rather than merely misconfigure one feature.
- The density of indexed macros makes port, queue, and BPID off-by-one mistakes likely.
- Several register families govern congestion behavior, so small threshold errors can turn into global packet loss or head-of-line blocking.

## Test/Build Signals
- Build-time confidence is mainly successful compilation of IPD-related code against the register names and union fields.
- Runtime signals are packet acceptance behavior, RED onset, backpressure counters, interrupt summaries, and clean drain/reset behavior during shutdown.
