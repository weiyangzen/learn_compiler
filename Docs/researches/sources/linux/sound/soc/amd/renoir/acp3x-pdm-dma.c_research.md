# Research: sources/linux/sound/soc/amd/renoir/acp3x-pdm-dma.c

## Purpose

`acp3x-pdm-dma.c` is the Renoir ACP3x PDM DMA capture driver. It exposes a DMIC capture PCM, programs ACP WOV/PDM DMA registers, handles PDM period interrupts, reports PCM position, and restores capture DMA state after resume.

## Important APIs/Data Structures

- `DRV_NAME` is `acp_rn_pdm_dma`.
- `pdm_gain` is a module parameter written into the WOV gain field.
- `acp_pdm_hardware_capture` defines 48 kHz stereo capture constraints.
- `pdm_irq_handler()` clears `PDM_DMA_STAT` and notifies the active capture stream.
- DMA helpers include `config_acp_dma()`, `init_pdm_ring_buffer()`, `start_pdm_dma()`, and `stop_pdm_dma()`.
- Component and DAI callbacks implement capture open/close, hw_params, pointer, pcm_new, and trigger.

## Control Flow

Probe reads IRQ flags from parent platform data, maps ACP MMIO, requests the IRQ, registers the PDM component/DAI, and enables runtime PM. Open allocates stream state, applies constraints, enables PDM interrupts, and records the capture substream. `hw_params` writes PTEs from the runtime DMA buffer and configures the PDM ring buffer/watermark. Trigger start sets two-channel mode and decimation, snapshots byte count, and starts PDM DMA if not already running. Trigger stop requests DMA shutdown and FIFO flush. Resume rebuilds DMA/ring state for an active capture stream and re-enables interrupts.

## Dependencies

The file depends on `rn_acp3x.h` for register constants, structures, MMIO helpers, and buffer limits. It uses ALSA SoC component/DAI APIs, PCM managed buffers, IRQ handling, platform resources, bitfield helpers, and runtime PM.

## Integration Points

`rn-pci-acp3x.c` creates the `acp_rn_pdm_dma` platform device with memory and IRQ resources and also creates `dmic-codec` and `acp_pdm_mach`. `acp3x-rn.c` binds this CPU/platform component to the DMIC codec.

## Risks

`disable_pdm_interrupts()` ORs with the inverse mask, which appears to set many interrupt-control bits rather than clearing only the PDM bit; this is a local risk visible in the file. The driver supports only two capture channels and fixed 48 kHz operation. DMA start/stop polling can time out if ACP reset/clock state is wrong.

## Test/Build Signals

Build signals include platform alias `acp_rn_pdm_dma`, one capture DAI, and resolved Renoir ACP register macros. Runtime signals are successful IRQ request, 48 kHz stereo capture open, period interrupts reaching `snd_pcm_period_elapsed()`, pointer movement from WOV linear counters, and resume restoring active capture buffers.
