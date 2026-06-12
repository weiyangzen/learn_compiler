# Research: sources/linux/sound/soc/amd/ps/ps-common.c

## Purpose

`ps-common.c` provides hardware-operation callbacks shared by the PS PCI driver for ACP6.3 and ACP7.x revisions. It centralizes ACP power-on, reset, interrupt setup, pin-config interpretation, SDW DMA period-thread dispatch, and suspend/resume behavior.

## Important APIs/Data Structures

- `acp63_hw_init_ops()` fills `struct acp_hw_ops` for ACP6.3.
- `acp70_hw_init_ops()` fills `struct acp_hw_ops` for ACP7.0, ACP7.1, and ACP7.2 style hardware.
- `acp63_init()` / `acp70_init()` power on, reset, enable interrupts, and configure `ACP_ZSC_DSP_CTRL`.
- `acp63_deinit()` / `acp70_deinit()` disable interrupts, reset, and park control bits.
- `acp63_get_config()` and `acp70_get_config()` decode `ACP_PIN_CONFIG` into PDM and SoundWire capability flags.
- `acp63_sdw_dma_irq_thread()` and `acp70_sdw_dma_irq_thread()` turn latched DMA interrupt flags into `snd_pcm_period_elapsed()` calls.

## Control Flow

The PCI driver allocates `struct acp_hw_ops` and calls one of the exported init-op fillers based on PCI revision. Later generic wrappers invoke the selected callbacks. Init first powers the ACP domain, writes `ACP_CONTROL`, performs a soft reset, enables top-level interrupts, and clears DSP sleep control. Suspend saves SoundWire pad/keeper state when SoundWire is active, may leave the controller lightly parked for enabled SDW links, or fully deinitializes ACP. Resume either clears ZSC control for already-enabled SDW or performs a full reinit and restores pad state.

## Dependencies

The file depends on `acp63.h` for register names, revision constants, config values, `struct acp63_dev_data`, `struct acp_hw_ops`, and DMA stream arrays. It uses kernel MMIO polling, runtime PM, and ALSA PCM period notification.

## Integration Points

`pci-ps.c` calls these ops through `acp_hw_init()`, `acp_hw_deinit()`, `acp_hw_get_config()`, and PM wrappers. SDW DMA platform data stored by `ps-sdw-dma.c` is consumed when the threaded IRQ callbacks notify live PCM substreams.

## Risks

ACP6.3 and ACP7.x differ in timeout constants, wake interrupt enablement, PME handling, and pin-config values. A wrong revision dispatch can silently select an invalid device mix. The SDW resume fast path depends on saved `sdw_en_stat`; stale state can skip needed hardware reinit.

## Test/Build Signals

Build requires both exported op-fillers to resolve for the PS PCI driver. Runtime signals include successful ACP power/reset polling, correct PDM/SDW capability flags from `ACP_PIN_CONFIG`, SDW DMA period elapsed callbacks after IRQs, and clean system/runtime suspend-resume cycles.
