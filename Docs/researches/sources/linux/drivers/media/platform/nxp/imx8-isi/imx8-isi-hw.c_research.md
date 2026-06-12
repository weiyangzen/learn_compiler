# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-hw.c

## Purpose

`imx8-isi-hw.c` centralizes low-level ISI channel register programming. It handles input/output DMA addresses, M2M triggering, scaling, cropping, color-space conversion, alpha and flip controls, panic thresholds, channel control, format programming, IRQ setup/status, clock/reset use-counting, resource acquisition, and channel chaining.

## Important APIs/Data Structures

- `mxc_isi_read()` and `mxc_isi_write()` wrap MMIO register access relative to `pipe->regs`.
- Buffer functions program input and output DMA addresses, including upper address registers for 36-bit DMA platforms.
- Pipeline configuration helpers compute scaling ratios, crop windows, CSC coefficients, panic thresholds, and channel control bits.
- Public control functions include `mxc_isi_channel_config()`, `mxc_isi_channel_set_input_format()`, `mxc_isi_channel_set_output_format()`, `mxc_isi_channel_set_alpha()`, and `mxc_isi_channel_set_flip()`.
- IRQ helpers include `mxc_isi_channel_irq_status()`, `mxc_isi_channel_irq_clear()`, and private enable/disable helpers using SoC-specific `mxc_isi_ier_reg` masks.
- Resource functions manage channel use count, IRQ handler ownership, available/acquired resources, and line-buffer chaining.

## Control Flow

Buffer setup writes lower 32-bit addresses to Y/U/V or input registers and writes upper bits when `has_36bit_dma` is set. Output buffer programming toggles the hardware load bit for buffer 1 or 2.

`mxc_isi_channel_config()` writes input image size, configures scaling, configures crop, selects CSC or bypass, sets panic thresholds, and updates `CHNL_CTRL` with input selection, source type, bypass state, and chaining state. Memory input selects the synthetic crossbar memory port; device input selects a physical port and fixed CSI-2 virtual channel 0.

Enable flow clears/enables IRQs, sets `CHNL_EN`, and relies on the channel having been reset and clocked through `mxc_isi_channel_get()`. Disable masks IRQs and clears `CHNL_EN`. M2M start pulses `READ_MEM` with a short sleep between clear and set.

Resource acquisition checks that no IRQ handler is already installed and that required resources are available. Bypass operation needs only the output buffer resource; non-bypass operation also needs the line buffer. Chaining borrows resources from the next channel, marks the current channel chained, and increments the next channel use count.

## Dependencies

- Linux delay, device, IO, and type helpers.
- Shared ISI state and platform data from `imx8-isi-core.h`.
- Register definitions from `imx8-isi-regs.h`.
- Caller-side pipe/video/M2M code must provide validated sizes, formats, input IDs, and resource sequencing.

## Integration Points

- Capture, pipe, and optional M2M code use this file's functions to program hardware channels.
- Platform data from core supplies IRQ mask layouts, panic-threshold fields, DMA address width, port count, and buffer-active behavior used elsewhere.
- Crossbar routing determines the source input passed into `mxc_isi_channel_config()`.
- Controls in `struct mxc_isi_video` map to alpha and flip programming functions.
- Channel chaining supports wider images by combining line buffer resources across adjacent channels.

## Risks

- Scaling-ratio calculations divide by output dimensions; callers must guarantee nonzero validated widths/heights.
- `mxc_isi_channel_set_panic_threshold()` assumes `pipe->isi->pdata->set_thd` is non-null.
- `__mxc_isi_channel_put()` decrements `use_count` without an underflow check; caller balance is required.
- Chaining assumes `pipe + 1` is the adjacent channel and must not be called for the last channel; there is a defensive `WARN_ON`.
- Regmap/MMIO write failures are not observable through these helpers, so hardware programming errors surface only through runtime behavior or IRQ/status.
- CSI-2 virtual channel is hard-coded to 0 in device-input configuration.

## Test/Build Signals

- Build validates register macro coverage and function prototypes against the shared header.
- Runtime tests should cover 32-bit and 36-bit DMA addressing, output buffer slot switching, memory-to-memory start, bypass and non-bypass acquisition, scaler/crop/CSC combinations, alpha/flip controls, IRQ status clearing, channel get/put balance, and chained wide-frame capture.
