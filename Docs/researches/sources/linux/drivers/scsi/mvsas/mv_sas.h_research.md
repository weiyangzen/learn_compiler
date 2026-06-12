# Research: sources/linux/drivers/scsi/mvsas/mv_sas.h

## Purpose
Defines the shared `mvsas` controller contract used by the Marvell SAS driver core and chip-specific implementations: compile-time constants, debug macros, dispatch callbacks, chip geometry, per-host/per-PHY/per-port/per-device state, DMA slot layout metadata, and exported function prototypes.

## Important APIs/Data Structures
`struct mvs_dispatch` is the most important API surface. It abstracts chip initialization, MMIO mapping, interrupts, PHY register access, delivery/completion ring operations, register-set management, PRD creation, port-type detection, PHY reset/tuning, SPI access, DMA fixes, interrupt coalescing, non-standard NCQ handling, and optional GPIO writes. `struct mvs_chip_info` records host/PHY counts and queue/FIS/slot geometry. Runtime structures include `struct mvs_info` for one hardware instance, `struct mvs_prv_info` for multi-host private data, `struct mvs_phy`, `struct mvs_port`, `struct mvs_device`, `struct mvs_slot_info`, `struct mvs_wq`, and `struct mvs_task_exec_info`.

## Control Flow
The header does not implement control flow, but it defines how control flows between layers. Upper libsas-facing functions such as `mvs_queue_command`, `mvs_dev_found`, `mvs_int_rx`, and task-management callbacks operate on `struct mvs_info` and `struct mvs_device`. Those functions call through `MVS_CHIP_DISP`, which resolves to the selected `struct mvs_dispatch` in `mvi->chip->dispatch`, allowing common code to issue chip-specific operations without knowing register layout details.

## Dependencies
Includes Linux kernel, module, spinlock, delay, DMA, PCI, platform, interrupt, slab/vmalloc, unaligned-access, libsas, SCSI, TCQ, SAS ATA, and local `mv_defs.h` definitions. External globals include `interrupt_coalescing`, target-mode placeholders, and the `mvs_64xx_dispatch` and `mvs_94xx_dispatch` dispatch tables.

## Integration Points
This file is included by the common `mv_sas.c` logic and by chip-specific `mvsas` source files. It exposes the common driver entry points that PCI/platform glue and libsas callback tables use, while the dispatch table lets 64xx/94xx backends plug in register and descriptor operations. The FIS address macros and slot/ring structures define the memory layout contract shared by command construction and interrupt completion.

## Risks
Many sizes are derived from `mvi->chip` fields, such as `MVS_MAX_SG`, `MVS_CHIP_SLOT_SZ`, and `MVS_RX_FISL_SZ`; incorrect chip geometry corrupts DMA layout. `struct mvs_info` ends with a flexible `slot_info[]`, so allocation size must match slot count. Several fields are accessed under `mvi->lock` in implementation code, but the header itself does not enforce locking. Dispatch callbacks are mandatory for most paths, so a partially populated backend can fail at runtime. The SAS address, HBA info page, PHY tuning, and FIS macros encode hardware-specific layout assumptions that must stay consistent with firmware/register definitions.

## Test/Build Signals
Build signals include clean compilation of all `mvsas` objects that include this header and type agreement with chip dispatch definitions. Runtime validation should confirm that selected chip info reports correct PHY/slot/SG/FIS sizing, that all dispatch callbacks used by `mv_sas.c` are initialized, that flexible allocation covers every slot, and that libsas callbacks declared here are wired by the host driver.
