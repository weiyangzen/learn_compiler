# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_etf_regs.h

## Purpose
Defines the Embedded Trace FIFO register bank for TPC0 EML. The layout matches a trace buffer component with sizing, status, read/write pointers, trigger/control state, formatter/flush control, and identification registers.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_EML_ETF_*` family. Important structures include the circular buffer state (`RRP`, `RWP`, `LBUFLEVEL`, `CBUFLEVEL`, `BUFWM`) and the trace-control set (`TRG`, `CTL`, `FFSR`, `FFCR`, `PSCR`). The header exports 45 address macros over the range `0x2004`-`0x2FFC`; representative entries are `mmDCORE0_TPC0_EML_ETF_RSZ`, `mmDCORE0_TPC0_EML_ETF_STS`, `mmDCORE0_TPC0_EML_ETF_RRD`, `mmDCORE0_TPC0_EML_ETF_RRP`, `mmDCORE0_TPC0_EML_ETF_RWP`, `mmDCORE0_TPC0_EML_ETF_TRG`.

## Control Flow
Software would configure ETF mode and trigger state, enable capture, observe buffer levels and pointers while trace is collected, and drain or inspect the buffer through the ETF data paths.

## Dependencies
Depends on tracing and debug infrastructure plus code that understands ETF operating modes and any surrounding trace routing.

## Integration Points
Integrates with TPC0 trace capture and likely sits downstream of the funnel and upstream of host-side debug tooling.

## Risks
Trace buffers are stateful, so stale pointers or incorrect mode bits can make captures appear empty or corrupt. Buffer wrap and watermark semantics are easy to mishandle.

## Test/Build Signals
Build signal is limited to inclusion. Runtime validation would be nonzero buffer activity, consistent pointer movement, and decodable trace output.
