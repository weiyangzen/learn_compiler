# Research: sources/linux/drivers/ata/sata_dwc_460ex.c

## Purpose
This file drives the Synopsys DesignWare Cores SATA controller used on AMCC 460ex-style platforms. It combines libata SFF/NCQ support with an external DMAEngine-backed data path, optional legacy DMA support, custom interrupt handling, PHY control, and platform-device probing from device tree.

## Important APIs/data structures
- `struct sata_dwc_regs`: MMIO model of controller-specific registers such as `dmacr`, `intpr`, `intmr`, `errmr`, and `dmadr`.
- `struct sata_dwc_device`: host-global state including MMIO register block, issued/queued NCQ masks, PHY handle, DMA register physical address, and optional old DMA chip.
- `struct sata_dwc_device_port`: per-port state for command-issue state, DMA pending state, DMA descriptors, DMA interrupt accounting, and DMA channel.
- SCR accessors `sata_dwc_scr_read()` / `sata_dwc_scr_write()`.
- DMA path functions: `dma_dwc_xfer_setup()`, `dma_dwc_xfer_done()`, `sata_dwc_bmdma_start_by_tag()`, `sata_dwc_clear_dmacr()`, `sata_dwc_dma_xfer_complete()`.
- Command issue/completion functions: `sata_dwc_qc_issue()`, `sata_dwc_qc_complete()`, `sata_dwc_bmdma_setup()`.
- Interrupt handler `sata_dwc_isr()` with separate logic for error, NEWFP/NCQ setup, non-NCQ completion, and NCQ completion mask handling.
- `sata_dwc_port_start()` / `sata_dwc_port_stop()`: allocate per-port state, request DMA channel, power the PHY, and configure burst and DMA control registers.
- `sata_dwc_probe()`: maps resources, reads controller ID/version, enables interrupts, acquires IRQ and PHY, optionally initializes old DMA support, and activates libata.

## Control flow
Platform probe allocates `ata_host` plus `sata_dwc_device`, maps the controller resource, initializes the port register windows and SCR base, reads ID/version, enables controller interrupts, resolves IRQ and DMA/PHY resources, then activates the host with `ata_host_activate()`. Port startup allocates per-port state, requests a DMA channel, powers on the PHY, clears SError, and initializes DMA control registers. For DMA commands, `sata_dwc_qc_issue()` prepares a DMAEngine descriptor and either starts NCQ bookkeeping manually or defers to `ata_bmdma_qc_issue()` for non-NCQ commands. Completion requires coordinating SATA controller interrupts with DMA completion callbacks; the code tracks `cmd_issued`, `dma_pending`, and a per-port interrupt count so a DMA command only completes after both relevant interrupts are observed. Errors route through `sata_dwc_error_intr()` and libata abort/error-handling paths. Reset uses `sata_sff_hardreset()` plus controller-specific interrupt/DMA reinitialization.

## Dependencies
- Platform-device and device-tree infrastructure.
- Generic DMAEngine API, with optional legacy DesignWare DMA integration under `CONFIG_SATA_DWC_OLD_DMA`.
- Generic PHY framework.
- libata SFF/NCQ core and tracing hooks.
- Resource mapping helpers such as `devm_platform_get_and_ioremap_resource()`.

## Integration points
- Registered as platform driver `sata-dwc` with OF match `amcc,sata-460ex`.
- Uses `ATA_FLAG_SATA | ATA_FLAG_NCQ`, but the host template effectively constrains practical queueing because comments state NCQ handling is not fully correct.
- Integrates with libata via custom `ata_port_operations` overriding issue, BMDMA setup/start, SCR access, reset, and port lifecycle.
- Optional legacy DMA interrupt/resource path consumes a second DT IRQ/resource.

## Risks
- The file itself states NCQ is not handled correctly and limits queue depth behavior as a workaround.
- DMA completion depends on pairing controller interrupts and DMA callback interrupts; mismatch can leave commands stuck or complete too early.
- `clear_interrupt_bit()` ignores its `bit` argument and simply mirrors `intpr` back, which is functionally blunt and could mask debugging detail.
- Considerable state is tracked manually per tag (`cmd_issued`, `dma_pending`, `sactive_issued`), making race or recovery bugs likely.

## Test/build signals
- Platform-driver-only module with OF matching and optional old-DMA conditional code.
- Host template uses `ATA_NCQ_SHT` and custom `dma_boundary = 0x1fff`, signaling a controller-specific burst/FIS boundary constraint.
- Probe logs controller ID/version and depends on DMA/PHY resources being described in device tree.
