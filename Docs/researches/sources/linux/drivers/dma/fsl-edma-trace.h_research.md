# Research: sources/linux/drivers/dma/fsl-edma-trace.h

## Purpose
This header defines tracepoints for the eDMA driver. It gives the common code a standardized way to emit MMIO read/write logs and TCD-content dumps without hardwiring print statements into hot paths.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(edma_log_io)` defines the common payload for MMIO logging events: engine pointer, address, and 32-bit value.
- `DEFINE_EVENT(..., edma_readl)`, `edma_writel`, `edma_readw`, `edma_writew`, `edma_readb`, and `edma_writeb` instantiate concrete tracepoints for I/O activity.
- `DECLARE_EVENT_CLASS(edma_log_tcd)` defines a richer trace payload containing all important TCD fields after conversion to CPU endianness.
- `DEFINE_EVENT(..., edma_fill_tcd)` provides the tracepoint emitted when software TCDs are populated.
- The include-path/file macros and final `#include <trace/define_trace.h>` are the standard kernel tracepoint plumbing.

## Control Flow
The control flow is indirect:
1. The common MMIO accessors and TCD fill helpers call `trace_edma_*()` hooks.
2. When tracing is enabled, these event definitions turn those hooks into emitted trace records.
3. When tracing is disabled, the hooks compile down to near-zero overhead stubs under the normal kernel tracepoint model.

## Dependencies
- Linux tracing infrastructure from `<linux/tracepoint.h>`.
- eDMA runtime structs and TCD field conversion helpers supplied by `fsl-edma-common.h`.

## Integration Points
- Included by `fsl-edma-common.h` after the core struct definitions so the tracepoint payload types can reference `struct fsl_edma_engine` and `struct fsl_edma_chan`.
- Materializes via `CREATE_TRACE_POINTS` in `fsl-edma-trace.c`.
- Consumed at runtime by the common register accessors and TCD fill logic.

## Risks
- Tracepoint field formatting assumes `membase`-relative offsets are meaningful for all logged addresses.
- The TCD trace event relies on helper macros that branch on `FSL_EDMA_DRV_TCD64`; if those helpers or flags are wrong, trace output may misrepresent hardware state.

## Test/Build Signals
- Build signal is successful tracepoint generation together with `fsl-edma-trace.c`.
- Runtime signal is the presence of `fsl_edma:*` events and sensible register/TCD payloads during DMA activity.
