# Research: sources/linux/sound/soc/sprd/sprd-mcdt.h

## Purpose
`sprd-mcdt.h` defines the public interface for the Spreadtrum MCDT controller. It lets other audio drivers request FIFO channels, configure interrupt or DMA operation, perform manual FIFO I/O, and compile cleanly when MCDT support is disabled.

## Important APIs/Data Structures
- `enum sprd_mcdt_channel_type` distinguishes DAC, ADC, and unknown channels.
- `enum sprd_mcdt_dma_chan` names the five MCDT DMA request channels.
- `struct sprd_mcdt_chan_callback` carries an IRQ notification callback and opaque data pointer.
- `struct sprd_mcdt_chan` exposes channel ID, type, FIFO physical address, callback state, mode flags, and list linkage while warning users not to modify fields.
- Function prototypes are conditionally real when `CONFIG_SND_SOC_SPRD_MCDT` is enabled and inline stubs otherwise.

## Control Flow
Consumers call `sprd_mcdt_request_chan()` with a logical channel and ADC/DAC type, then select one mode: manual FIFO read/write, interrupt-assisted FIFO read/write, or DMA. On teardown they call `sprd_mcdt_free_chan()`, which the implementation uses to disable modes and return the descriptor to the available list. When MCDT support is not built, request returns `NULL`, enabling error paths in consumers.

## Dependencies
The header assumes kernel basic types, `struct list_head`, `bool`, `dma_addr_t`-style address use through `unsigned long fifo_phys`, and the config symbol `CONFIG_SND_SOC_SPRD_MCDT`. The opaque `struct sprd_mcdt_dev` is intentionally only defined by the C implementation.

## Integration Points
This is the contract between `sprd-mcdt.c` and Spreadtrum PCM/compress or codec glue code that needs a FIFO-backed DMA endpoint. The most important integration field is `fifo_phys`, which feeds DMA slave `src_addr` or `dst_addr`; the most important lifecycle pair is request/free.

## Risks
The disabled-config fallback implementations are non-static function definitions in the header, which can be fragile if included by multiple compilation units in a build configuration where the real driver is off. `sprd_mcdt_chan_read()` returns `0` in the stub while write/configuration stubs return `-EINVAL`, so callers must treat `NULL` channel acquisition as the primary failure signal. Exposing internals in `struct sprd_mcdt_chan` can tempt consumers to mutate driver-owned state.

## Test/Build Signals
Compile with and without `CONFIG_SND_SOC_SPRD_MCDT` to exercise the real-prototype and stub paths. Integration tests should verify consumers handle `NULL` channel requests, preserve the request/free lifecycle, and pass valid watermarks and DMA channel numbers before starting transfers.
