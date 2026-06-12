# Research: sources/linux/sound/soc/amd/ps/ps-pdm-dma.c

## Purpose

`ps-pdm-dma.c` implements the ALSA SoC PCM/component and DAI driver for ACP6.3/ACP7.x PDM digital microphone capture. It programs the PDM ring buffer, page table entries, PDM clock/gain, DMA enable state, and PCM pointer reporting.

## Important APIs/Data Structures

- `DRV_NAME` is `acp_ps_pdm_dma`.
- `pdm_gain` is a module parameter clamped into the ACP WOV gain field.
- `acp63_pdm_hardware_capture` restricts capture to 48 kHz, stereo, 32-bit samples, and fixed period/buffer bounds.
- `struct pdm_dev_data` stores the mapped ACP base, current capture substream, and shared ACP lock.
- `struct pdm_stream_instance` stores DMA address, page count, byte baseline, and ACP base for one PCM stream.
- Component callbacks include `open`, `close`, `hw_params`, `pointer`, and `pcm_new`; DAI trigger starts/stops PDM DMA.

## Control Flow

Probe maps the memory resource supplied by the PCI parent, borrows the parent ACP mutex, registers one PDM DAI/component, and enables runtime PM. Open allocates stream-private state, applies PCM hardware constraints, enables the PDM interrupt bit under the shared lock, and records the capture substream. `hw_params` builds ACP SRAM PTEs and writes the WOV ring buffer address, size, and watermark. Trigger start programs channels and decimation, snapshots the byte counter, and starts PDM DMA if needed. Stop requests DMA shutdown, disables PDM, and flushes the FIFO. Resume restores DMA/ring state for an active capture stream.

## Dependencies

The driver depends on `acp63.h` for register offsets, constants, structures, and lock ownership. It uses ALSA SoC component/DAI APIs, PCM managed buffers, MMIO, bitfield helpers, and runtime PM.

## Integration Points

`pci-ps.c` creates the `acp_ps_pdm_dma` and `dmic-codec` devices and handles the PDM interrupt status bit by calling `snd_pcm_period_elapsed()` on `capture_stream`. `ps-mach.c` binds this component to the DMIC codec.

## Risks

Interrupt enable/disable must coordinate with the parent IRQ handler through `acp_lock`. The driver supports only two-channel capture; unsupported channel counts fail trigger. Pointer math depends on the hardware linear counter advancing monotonically relative to the saved baseline. Timeout loops on DMA start/stop are sensitive to ACP clock/reset state.

## Test/Build Signals

Build signals include platform alias `acp_ps_pdm_dma`, one DAI named `acp_ps_pdm_dma.0`, and resolved PDM constants. Runtime signals are successful card capture open at 48 kHz stereo S32_LE, period interrupts from the parent PCI IRQ, valid pointer movement, and suspend/resume preserving an active capture buffer.
