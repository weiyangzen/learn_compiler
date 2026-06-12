# Research: sources/linux/drivers/scsi/arcmsr/arcmsr.h

## Purpose
This header is the shared hardware and driver contract for the Areca `arcmsr` SCSI RAID driver. It defines adapter limits, firmware command codes, message-unit register layouts, DMA command formats, per-adapter state, command-control blocks, and the cross-file APIs used by `arcmsr_hba.c` and `arcmsr_attr.c`.

## Important APIs/Data Structures
- Driver limits and identity include `ARCMSR_NAME`, `ARCMSR_DRIVER_VERSION`, queue depth bounds, target/LUN limits, scatter-gather defaults, transfer-size limits, and Areca PCI device IDs.
- `struct CMD_MESSAGE` and `struct CMD_MESSAGE_FIELD` describe the management-message payload used by READ/WRITE BUFFER style user commands and sysfs message-unit access. `ARCMSR_API_DATA_BUFLEN` caps each transfer at 1032 bytes.
- `struct SG32ENTRY` and `struct SG64ENTRY` encode DMA scatter-gather entries. The high-address form uses `IS_SG64_ADDR` in the length field.
- `struct QBUFFER` is the 128-byte firmware queue buffer shape: a 32-bit length followed by 124 bytes of data.
- `struct FIRMWARE_INFO` and firmware signature/message constants define the get/set config contract and adapter cache/background-rebuild commands.
- `struct ARCMSR_CDB` is the firmware-facing command descriptor. It carries bus/target/LUN, CDB bytes, data length, SG entries, message context, device status, and sense data.
- `struct MessageUnit_A` through `struct MessageUnit_F` model the memory-mapped registers and queue buffers for the supported adapter generations.
- `struct AdapterControlBlock` is the central runtime state object. It stores adapter type, PCI/SCSI host handles, mapped register bases, locks, flags, CCB pool pointers, DMA areas, user message ring buffers, firmware metadata, device map, timers, work item, interrupt/queue state, and optional XOR buffer state.
- `struct CommandControlBlock` binds one Linux `scsi_cmnd` to one firmware CDB and records DMA address, CCB size, SMID, flags, and lifecycle state.
- Externs expose message transfer and sysfs functions: `arcmsr_write_ioctldata2iop`, `arcmsr_Read_iop_rqbuffer_data`, `arcmsr_clear_iop2drv_rqueue_buffer`, `arcmsr_get_iop_rqbuffer`, `arcmsr_host_groups`, `arcmsr_alloc_sysfs_attr`, and `arcmsr_free_sysfs_attr`.

## Control Flow
The header has no executable control flow, but it defines the state transitions used by the C files. SCSI commands are represented as `CommandControlBlock` objects with `ARCMSR_CCB_START`, `ARCMSR_CCB_DONE`, or abort/error states. Adapter lifecycle and recovery decisions are tracked in `AdapterControlBlock.acb_flags`, including IOP initialization, bus reset, abort, adapter removal, firmware trap, and message-buffer conditions. Firmware communication is dispatched by adapter type, using the matching message-unit structure and register constants.

## Dependencies
This file depends on Linux interrupt types and forward-declares `struct device_attribute`; the structures also assume kernel SCSI, PCI, DMA, timer, spinlock, list, workqueue, and MMIO conventions supplied by including C files. It uses endian-aware integer types for firmware-visible SG entries and `__iomem` annotations for mapped registers.

## Integration Points
- `arcmsr_hba.c` consumes nearly all constants and structures to probe PCI devices, allocate DMA/CCB pools, post commands, handle interrupts, perform resets, and transfer firmware messages.
- `arcmsr_attr.c` uses `AdapterControlBlock`, `QBUFFER`, message constants, buffer sizes, and exported helper prototypes to implement sysfs management attributes.
- The SCSI host template in the HBA source references `arcmsr_host_groups`, which is declared here and defined by the attribute source.
- Adapter type constants are the switch keys for register mapping, firmware config retrieval, interrupt handling, command posting, and reset/cache/background-rebuild paths.

## Risks
- Register-layout structures must exactly match hardware offsets; field drift or packing mistakes can corrupt MMIO access.
- The CDB and SG layout is firmware ABI. Changes to length flags, 32-bit versus 64-bit SG encoding, or CCB alignment can break DMA command submission.
- `AdapterControlBlock` mixes lifecycle flags, interrupt state, DMA state, and sysfs buffers; races are mitigated by per-purpose spinlocks, but incorrect lock use in C files can expose ring-buffer or CCB-list corruption.
- Several adapter generations share similar but not identical doorbell/message semantics; type E and type F overlap in places but still require distinct queue fields.
- Constants such as queue depth, max target, and buffer size are used across allocation, sysfs, and SCSI command paths, so changing them requires cross-checking memory sizing and firmware limits.

## Test/Build Signals
- Build coverage should include the `arcmsr` object with all declarations visible to both `arcmsr_hba.c` and `arcmsr_attr.c`.
- Useful warning signals are sparse/compile checks around `__iomem`, endian conversions, packed SG entries, and format-width assumptions.
- Runtime validation requires PCI IDs that map to adapter types A through F, exercising CCB posting, interrupt completion, firmware config reads, sysfs message buffers, reset/abort paths, and DMA masks.
