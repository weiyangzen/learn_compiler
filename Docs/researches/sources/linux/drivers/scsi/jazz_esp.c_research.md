# Research: sources/linux/drivers/scsi/jazz_esp.c

## Purpose
Provides the ESP SCSI front-end driver for MIPS JAZZ platform devices, adapting generic ESP SCSI core operations to JAZZ register and VDMA interfaces.

## Important APIs/Data Structures
Defines `jazz_esp_ops` as a `struct esp_driver_ops` with register access, IRQ pending, DMA reset/drain/invalidate, DMA command, and DMA error callbacks. Platform entry points are `esp_jazz_probe` and `esp_jazz_remove`, registered through `module_platform_driver`.

## Control Flow
Probe allocates a SCSI host with private `struct esp`, maps platform resources by using physical resource starts, allocates a coherent command block, requests the shared IRQ, initializes ESP identity/frequency fields, stores driver data, and registers with the ESP core. DMA command setup programs ESP transfer counts, configures JAZZ VDMA direction/address/count, enables VDMA, and issues the ESP DMA command. Remove unregisters the ESP core, frees IRQ and coherent memory, and drops the host reference.

## Dependencies
Depends on generic ESP SCSI core (`esp_scsi.h`), SCSI host APIs, platform device resources, Linux DMA coherent allocation, MIPS JAZZ and JAZZ VDMA helpers, IRQ APIs, and low-level memory-mapped I/O access.

## Integration Points
The platform driver binds to `"jazz_esp"` devices. The generic ESP core calls `jazz_esp_ops` for hardware-specific register and DMA behavior, while the SCSI midlayer sees the registered ESP host.

## Risks
The code casts resource starts directly to I/O pointers rather than ioremap-style managed mappings, matching platform expectations but sensitive to resource correctness. DMA direction naming is easy to invert because `write` selects `DMA_MODE_READ`. IRQ and coherent-memory cleanup must follow probe failure labels precisely.

## Test/Build Signals
Build on MIPS JAZZ with ESP SCSI enabled. Validate platform probe/remove, interrupt delivery, DMA reads/writes, DMA error detection for memory/address interrupts, command-block allocation failure paths, and SCSI device scan through the generic ESP core.
