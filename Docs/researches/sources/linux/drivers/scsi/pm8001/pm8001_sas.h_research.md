# Research: sources/linux/drivers/scsi/pm8001/pm8001_sas.h

## Purpose

`pm8001_sas.h` is the shared driver contract for the pm8001 SAS/SATA adapter code. It collects kernel includes, driver identity, logging masks, firmware table constants, fatal/forensic dump definitions, hardware dispatch interfaces, core HBA/PHY/port/device/CCB/queue data structures, firmware-control payload layouts, exported prototypes, and inline CCB helpers.

The header is the integration surface between initialization, libsas runtime code, chip-specific MPI/HWI code, sysfs/control code, and event/trace handling.

## Important APIs and Data Structures

- Driver identity and logging: `DRV_NAME`, `DRV_VERSION`, `PM8001_*_LOGGING`, `pm8001_info()`, and `pm8001_dbg()`.
- Chip identification helpers: `IS_SPCV_12G()`, `pm8001_chip_info`, and `PM8001_CHIP_DISP`.
- `struct pm8001_dispatch` defines the hardware abstraction layer. It contains callbacks for chip init/reset/I/O mapping, interrupts, PRD construction, SMP/SSP/SATA requests, PHY control, device registration, task abort, task management, NVMD and firmware updates, device state, diagnostics, fatal-error checks, and hardware event ACK.
- Topology structures: `pm8001_port`, `pm8001_phy`, and `pm8001_device` bridge libsas objects with firmware IDs, port/PHY state, completions, and running request accounting.
- I/O structures: `pm8001_prd`, `pm8001_prd_imt`, and `pm8001_ccb_info` describe per-command scatter-gather/PRD state, task linkage, tags, target device, firmware-control context, and retry state.
- Firmware/queue memory structures: `mpi_mem`, `mpi_mem_req`, `inbound_queue_table`, `outbound_queue_table`, `main_cfg_table`, `general_status_table`, and `sas_phy_attribute_table`.
- `struct pm8001_hba_info` is the central adapter object, containing identity, locks, PCI/device pointers, BAR mappings, firmware tables, queues, SAS/SCSI pointers, chip information, completions, reserved tags, PHYs, ports, devices, CCBs, interrupt/tasklet state, firmware/error state, queue offsets, event log state, and mutexes.
- Firmware-control structures include `pm8001_ioctl_payload`, `forensic_data`, `pm8001_fw_image_header`, `fw_flash_updata_info`, `fw_control_info`, and `fw_control_ex`.

## Control Flow

This header does not run control flow directly, but it shapes the driver flow. `pm8001_init.c` fills `pm8001_hba_info`, chooses a `pm8001_chip_info`, and reaches hardware operations through `PM8001_CHIP_DISP`. `pm8001_sas.c` uses the same HBA object for libsas callbacks, command submission, device registration, and error handling.

CCB allocation is partially implemented inline. `pm8001_ccb_alloc()` first checks whether a `sas_task` has an associated block request. If so, it derives the CCB tag from `rq->tag + PM8001_RESERVE_SLOT`; otherwise it allocates one of the reserved low tags with `pm8001_tag_alloc()`. It initializes the chosen `pm8001_ccb_info` with the task, target device, tag, and default retry/control state.

`pm8001_ccb_free()` clears the CCB fields to make in-use scans reliable, marks the tag invalid, and returns reserved tags through `pm8001_tag_free()`. Tags above the reserved range are ignored by `pm8001_tag_free()`, so block-layer request tags are not incorrectly returned to the reserved bitmap. `pm8001_ccb_task_free_done()` composes task cleanup with a memory barrier and final `task_done()` callback.

## Dependencies

- Linux kernel infrastructure: modules, PCI, DMA mapping, interrupts, workqueues, spinlocks, atomics, blk-mq, and device attributes.
- SCSI/libsas/libata headers: `libsas.h`, `scsi_tcq.h`, and `sas_ata.h`.
- Local constant definitions from `pm8001_defs.h`.
- External chip dispatch tables `pm8001_8001_dispatch` and `pm8001_80xx_dispatch`, plus many chip/MPI functions declared here and implemented outside the listed files.
- Sysfs/control integration through `pm8001_host_groups`, `pm8001_sdev_groups`, fatal dump helpers, and firmware/NVMD functions.

## Integration Points

- `pm8001_dispatch` is the primary boundary between common SAS logic and chip-specific implementations.
- `pm8001_hba_info` is shared across PCI probe/remove, interrupt handling, libsas callbacks, MPI command building, sysfs attributes, event handling, and firmware dump paths.
- The prototype block exports functions implemented in `pm8001_init.c`, `pm8001_sas.c`, and chip-specific source files so they can call into each other without circular local declarations.
- The CCB inline helpers integrate block-layer request tags with driver-reserved tags and are used by runtime command submission and completion paths.
- `pm8001_work` and `pm8001_wq` define the shared workqueue contract for deferred event handling.
- Fatal/forensic constants and structures integrate driver fatal-error reporting with firmware memory tables and sysfs dump readers.

## Risks

- Because this header exposes the central structures, field changes have broad ABI-like impact inside the driver and can break init, I/O, interrupt, firmware, and sysfs paths together.
- `PM8001_CHIP_DISP` assumes a local variable named `pm8001_ha` is in scope. This is concise but fragile when refactoring.
- The inline CCB allocator assumes request tags plus `PM8001_RESERVE_SLOT` fit inside the allocated `ccb_info` array sized during probe.
- `pm8001_ccb_free()` always calls `pm8001_tag_free()`, relying on that function to ignore non-reserved tags. Any change to tag ranges must preserve that contract.
- Several structures mirror firmware tables and packed DMA-visible formats; alignment, endianness, and field-size changes are high risk.
- `struct pm8001_hba_info` mixes lifecycle-owned resources with runtime state. Teardown code must know which fields are allocated, mapped, registered, or merely cached.

## Test and Build Signals

- Compile coverage should catch prototype mismatches, missing dispatch callbacks, and structure field drift across common and chip-specific pm8001 files.
- Sparse-style checks are valuable for `__iomem` fields, DMA addresses, packed structures, and endian-tagged members.
- Runtime evidence for correct header contracts includes valid CCB tag allocation/free behavior, working per-chip dispatch selection, successful firmware queue setup, stable libsas device discovery, and readable sysfs host/device attribute groups.
- Tag-stress testing should cover both reserved internal tags and block-layer request tags to verify `PM8001_RESERVE_SLOT` partitioning and CCB array bounds.
