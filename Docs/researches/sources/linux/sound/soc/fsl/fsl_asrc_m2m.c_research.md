# Research: sources/linux/sound/soc/fsl/fsl_asrc_m2m.c

## Purpose

This file implements the ASRC memory-to-memory conversion interface using ALSA compressed offload task APIs. It exposes PCM sample-rate conversion as an accelerator device with DMA-buf-backed input/output buffers and uses ASRC hardware plus DMAengine to move data between memory and ASRC FIFOs.

## Important APIs and Data Structures

- `ASRC_M2M_BUFFER_SIZE` and `ASRC_M2M_PERIOD_SIZE` define maximum DMA-buf and scatter-gather segment sizing.
- `asrc_input_dma_callback()` and `asrc_output_dma_callback()` complete per-direction conversions.
- `asrc_read_last_fifo()` drains remaining ASRC output FIFO words into the output DMA buffer after DMA completion.
- `asrc_dmaconfig()` configures a DMA channel, builds a scatterlist over the buffer, and prepares a slave SG descriptor.
- `asrc_m2m_device_run()` is the main conversion routine. It validates input size, configures input/output DMA, starts DMA and ASRC in SoC-specific order, waits for completions, drains residual FIFO data, and reports output payload size.
- Compressed callbacks `fsl_asrc_m2m_comp_open()`, `set_params()`, `task_create()`, `task_start()`, `task_free()`, and `free()` manage stream, pair, DMA buffers, pair allocation, and conversion tasks.
- DMA-buf ops provide mmap, map, unmap, and release hooks for the input/output task buffers.
- `fsl_asrc_m2m_init()` creates and registers an ALSA compressed card; `fsl_asrc_m2m_exit()` frees it.
- Suspend/resume helpers terminate pending DMA completions and re-prime ASRC pair state.

## Control Flow

Open allocates a pair plus private extension, initializes completions, allocates two device DMA buffers, and powers up ASRC. `set_params` validates input/output PCM formats, rates, and matching channel counts against `asrc->m2m_get_cap()`. `task_create` exports input and output DMA-bufs, requests an ASRC pair, prepares the pair, and requests IN/OUT DMA channels. `task_start` calls `asrc_m2m_device_run()`, which configures SG DMA for the task input and predicted output length, starts DMA and ASRC, waits up to ten seconds per direction, drains trailing FIFO data, and updates `task->output_size`. `task_free` stops/unprepares/releases the pair and DMA channels. Stream free releases buffers and runtime PM.

## Dependencies

The file depends on ALSA compressed offload task APIs, DMA-buf export/map APIs, DMAengine, IMX DMA includes, runtime PM, ALSA DMA buffer helpers, and callback hooks in `struct fsl_asrc`. It relies on the ASRC core for pair allocation, FIFO addressing, maxburst calculation, conversion setup/start/stop, output length prediction, capabilities, and suspend/resume pair behavior.

## Integration Points

- Initialized by `fsl_asrc.c` after the ASRC DAI/component is registered.
- Uses `asrc->request_pair`, `release_pair`, `m2m_prepare`, `m2m_start`, `m2m_stop`, `get_dma_channel`, `get_fifo_addr`, `m2m_calc_out_len`, and `m2m_get_maxburst`.
- Exposes a separate sound card named `ASRC-M2M` with compressed accelerator stream `ASRC M2M`.
- DMA-buf task buffers let userspace or other kernel clients map the conversion buffers.
- System suspend path cooperates with `fsl_asrc.c` through exported suspend/resume functions.

## Risks

- `fsl_asrc_m2m_comp_task_create()` exports the input DMA-buf before exporting output; if output export fails, the input DMA-buf is not explicitly put in this function.
- Error paths after pair preparation and channel requests must release pair state exactly once; missed cleanup can consume ASRC pairs or DMA channels.
- `asrc_read_last_fifo()` writes residual data based on output format width and `*length`; incorrect length prediction or width handling can overrun the fixed buffer, though it checks total length against the max.
- Output length calculation is supplied by the core and may return zero or negative-like values if rates/buffer sizes are pathological; `asrc_m2m_device_run()` only configures output DMA when the length is positive.
- `wait_for_completion_interruptible_timeout()` return values are treated only as zero timeout versus success; interrupted waits returning negative values are not distinguished.
- DMA-buf release intentionally does not free buffers because stream release owns them; lifetime assumptions must remain aligned.

## Test and Build Signals

- Build requires `MODULE_IMPORT_NS("DMA_BUF")` consumers and the compressed offload task API definitions.
- Runtime tests should cover capability queries, format/rate rejection, one-shot conversion, repeated task create/start/free, mmap/map/unmap of DMA-bufs, suspend during pending conversion, and both `start_before_dma` SoC behaviors.
- Useful logs include `failed to request pair`, `failed to start pair part one`, DMA channel acquisition failures, DMA task timeouts, and buffer size validation errors.
