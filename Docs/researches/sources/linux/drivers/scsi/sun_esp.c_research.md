# Research: sources/linux/drivers/scsi/sun_esp.c

## Purpose
`sun_esp.c` is the ESP/FAS SCSI frontend for SPARC SBUS systems. It discovers Open Firmware ESP/DMA devices, maps SBUS registers, configures DMA chip revisions and burst modes, provides ESP register/DMA operations to the generic `esp_scsi` core, and handles platform probe/remove for classic ESP and HME/FAS variants.

## Important APIs/Data Structures
The local `enum dvma_rev` identifies DMA controller revisions (`dvmarev0`, `dvmaesc1`, `dvmarev1`, `dvmarev2`, `dvmarev3`, `dvmarevplus`, `dvmahme`). `struct esp_driver_ops sbus_esp_ops` is the main core-facing interface. Probe helpers include `esp_sbus_setup_dma`, `esp_sbus_map_regs`, `esp_sbus_map_command_block`, `esp_sbus_register_irq`, and property readers for SCSI ID, differential mode, clock frequency, and burst sizes.

## Control Flow
The OF platform driver matches `SUNW,esp`, `SUNW,fas`, and `esp`. Probe locates the DMA device from the parent `espdma`/`dma` node or treats `SUNW,fas` as HME with embedded DMA. `esp_sbus_probe_one` allocates the SCSI host, marks wide capability for HME, maps DMA and ESP registers, allocates the command block, registers the IRQ, reads OF properties, clears an ESC1 reset bit if needed, stores driver data, and calls `scsi_esp_register`.

Runtime DMA control is revision-specific. Reset configures FAS/HME differently from older DVMA revisions, programs burst size and SBUS64 support, clears pending reads, and enables interrupts. Send-DMA programs ESP transfer counts, DMA address/count, direction, and command ordering differently for HME versus older chips. Remove unregisters the ESP core, disables DMA interrupts, frees IRQ and command memory, unmaps both register windows, drops the DMA platform-device reference, and releases the host.

## Dependencies
The file depends on SPARC SBUS I/O accessors, Open Firmware device APIs, platform devices, IRQ, coherent DMA, architecture DMA constants, and the generic ESP SCSI core. Device-tree properties such as `initiator-id`, `scsi-initiator-id`, `clock-frequency`, `burst-sizes`, and `differential` are part of its hardware contract.

## Integration Points
The driver integrates with OF platform matching and uses `of_find_device_by_node` to bind an ESP child to its DMA node. The generic ESP core receives hardware operations through `sbus_esp_ops`, and the SCSI midlayer is reached through `scsi_esp_register`. SBUS64 capability is configured through SBUS helper calls when supported.

## Risks
DMA revision handling is dense and hardware-specific; HME, ESC1, rev2, and rev3 paths have different reset, burst, count, and invalidate requirements. Incorrect OF resource association can map the wrong register bank, especially for HME where resource 0 is DMA and resource 1 is ESP. Busy-wait loops on DMA bits can indicate stuck hardware but do not abort registration by themselves. Device reference handling for `dma_of` must remain balanced.

## Test/Build Signals
Build requires SPARC/SBUS, OF platform, DMA, and ESP SCSI core support. Runtime signals include OF match, successful DMA device lookup, register mapping, IRQ request, property parsing, and `scsi_esp_register`. Test coverage should include classic ESP, FAS/HME wide-capable hardware, different DMA revisions, burst-size negotiation, interrupt disable on remove, and DMA drain/invalidate/send behavior.
