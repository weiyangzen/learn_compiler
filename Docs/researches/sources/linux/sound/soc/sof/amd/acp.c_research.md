# Research: sources/linux/sound/soc/sof/amd/acp.c

## Purpose
Implements the common AMD ACP hardware layer: probe/remove, power/reset, DMA descriptor execution, SHA firmware validation, scratch memory copies, IRQ handling, SoundWire setup, and PM callbacks.

## Important APIs/Data Structures
Exports `configure_and_run_dma()`, `configure_and_run_sha_dma()`, `acp_dma_status()`, scratch copy helpers, `amd_sof_acp_probe()`, `amd_sof_acp_remove()`, `amd_sof_acp_suspend()`, and `amd_sof_acp_resume()`. Uses `struct acp_dev_data`, `struct sof_amd_acp_desc`, `struct dma_descriptor`, and DMI quirk entries.

## Control Flow
Probe allocates ACP state, registers a DMIC codec platform device, maps the PCI BAR, powers/resets ACP, requests threaded IRQs, optionally scans/probes SoundWire, initializes mailbox windows, applies DMI quirks, enables interrupts, and initializes streams. IRQ handling separates DSP IPC, SoundWire, ACP errors, and ACP70 wake events. PM chooses full ACP reset or DSP-only reset when SoundWire clock-stop state is active.

## Dependencies
Depends on PCI, AMD SMN/PSP mailbox access, platform devices, IRQs, SoundWire AMD helpers, DMI, SOF ops, and ACP register offsets.

## Integration Points
Used as `.probe`, `.remove`, `.suspend`, and `.resume` by `sof_acp_common_ops`; loader and IPC files call its DMA and scratch helpers.

## Risks
Generation-specific register selection relies on PCI revision. Error paths must unregister DMIC and free IRQs. SoundWire wake handling assumes manager platform devices are present.

## Test/Build Signals
Boot logs should show ACP probe success, firmware boot, optional SoundWire detection, and no DMA/SHA timeout errors.
