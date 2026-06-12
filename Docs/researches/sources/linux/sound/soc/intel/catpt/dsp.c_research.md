# Research: sources/linux/sound/soc/intel/catpt/dsp.c

## Purpose
`dsp.c` handles low-level DSP hardware control for CATPT: DW DMA probing/configuration, host-DSP DMA copies, SRAM power gating, DSP stall/reset, clock/PLL switching, power-up/power-down sequencing, register defaulting, IRQ declarations, and device coredump creation.

## Important APIs/Data Structures
Public helpers include `catpt_dmac_probe()`, `catpt_dmac_remove()`, `catpt_dma_request_config_chan()`, `catpt_dma_memcpy_todsp()`, `catpt_dma_memcpy_fromdsp()`, `catpt_dsp_update_srampge()`, `catpt_dsp_stall()`, `catpt_dsp_update_lpclock()`, `catpt_dsp_power_up()`, `catpt_dsp_power_down()`, and `catpt_coredump()`. Internal coredump sections use `struct catpt_dump_section_hdr` with file, IRAM, DRAM, and register section IDs.

## Control Flow
DMA operations request a MEMCPY channel filtered to the CATPT device, configure slave widths/bursts, enable HMDC demand mode, submit a DMA memcpy, wait synchronously, and clear demand mode. Power-up disables clock gating, enters PCI D0, ungates SRAM, resets SHIM/SSP registers to defaults, restores MCLK/high clock, clears DSP reset, and unmasks IPC interrupt lines. Power-down resets/stalls hardware, moves to low-power clock, disables MCLK, restores defaults, gates SRAM, sets PCI D3hot, and reenables core clock gating. `catpt_dsp_update_lpclock()` chooses high clock if any stream is prepared, otherwise low power.

## Dependencies
It depends on Linux firmware/devcoredump, DMAEngine, DW DMA, PCI, PXA SSP register constants, and local `core.h`, `messages.h`, and `registers.h`. Hardware access is performed exclusively through register macros from `registers.h`.

## Integration Points
`device.c` calls the power and DMAC setup/teardown paths. `loader.c` and suspend code use DMA copy helpers for firmware and Dx context movement. `ipc.c` triggers `catpt_coredump()` after firmware core-dump notifications. `pcm.c` affects low-power clock selection by setting stream `prepared` state.

## Risks
The DMA helpers OR DSP-address masks into physical addresses, so incorrect address domains can corrupt transfers. SRAM gating depends on resource children accurately representing busy blocks; stale resources could power down active memory. Clock selection tolerates WAITI timeout only when moving to low power. Coredump size is assembled manually from resource sizes and register block constants.

## Test/Build Signals
Useful build signals are availability of DW DMA and devcoredump APIs. Runtime signals include successful DMA memcpy completion, no timeouts in SHIM polling, successful PCI D0/D3 transitions, correct SRAM dummy-read sanitization after ungating, and devcoredump payload creation on firmware dump notification.
