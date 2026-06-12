# Research: sources/linux/drivers/scsi/esas2r/esas2r_ioctl.c

## Purpose

`esas2r_ioctl.c` implements ESAS2R management interfaces for ATTO ExpressSAS R6xx controllers. It handles ATTO Express ioctl commands, CSMI commands, HBA management commands, SMP pass-through, firmware flash transfers, VDA requests, FS API requests, and NVRAM parameter writes. The file bridges user-visible ioctl/sysfs binary buffers to firmware requests built on `struct esas2r_request` and `struct esas2r_sg_context`.

## Important APIs and Data Structures

Key public entry points are `esas2r_ioctl_handler`, `esas2r_ioctl`, `handle_hba_ioctl`, `esas2r_write_params`, `esas2r_read_fw`, `esas2r_write_fw`, `esas2r_read_vda`, `esas2r_write_vda`, `esas2r_read_fs`, and `esas2r_write_fs`.

The central helper is `struct esas2r_buffered_ioctl`, which describes a management buffer, length, offset, firmware-build callback, and optional completion callback. Global buffered ioctl state is held in `esas2r_buffered_ioctl`, `esas2r_buffered_ioctl_addr`, `esas2r_buffered_ioctl_size`, `esas2r_buffered_ioctl_pcid`, and serialized by `buffered_ioctl_semaphore`.

Important callback groups include physical-address callbacks (`get_physaddr_fm_api`, `get_physaddr_fm_api_header`, `get_physaddr_buffered_ioctl`, `get_physaddr_vda`, `get_physaddr_fs_api`), request completion callbacks (`complete_fm_api_req`, `complete_nvr_req`, `complete_buffered_ioctl_req`, `vda_complete_req`, `fs_api_complete_req`), and ioctl-specific callbacks for SMP, CSMI, and HBA commands.

## Control Flow

`esas2r_ioctl_handler` validates the Express ioctl command range, copies an `atto_express_ioctl` from user space, checks the signature, selects an adapter either from `hostdata` or a requested channel, dispatches by command, maps kernel errors back to ATTO return codes, and always copies the status-bearing ioctl object back to user space.

Buffered ioctl flow starts in `handle_buffered_ioctl`. It serializes access, allocates or grows one coherent DMA buffer, copies the caller's ioctl payload into it, allocates an internal request, initializes an S/G context, invokes the supplied callback to build and start a firmware request, waits on the adapter waiter if the request is asynchronous, runs a done callback if present, frees the request, copies the coherent buffer back to the caller object, and releases the semaphore.

CSMI flow handles simple controller and address queries locally, rejects unsupported RAID or firmware-download commands, and tunnels PHY, SMP, SSP, STP, SATA signature, connector, and task-management functions through VDA ioctl requests. HBA flow similarly handles adapter information, adapter address, coredump trace, SCSI pass-through, device address, adapter control, and device info locally where possible, with selected functions tunneled to firmware.

Firmware, VDA, and FS sysfs-style flows use write-then-read semantics. A write caches or allocates the command buffer; a read at offset zero submits the cached request to firmware, waits for completion when required, then copies the response back in chunks. Firmware FM API downloads cache full images and uploads allocate a DMA buffer on the read side.

## Dependencies

This file includes `<linux/bitfield.h>` and `esas2r.h`. It depends on DMA coherent allocation, user-copy helpers, wait queues, mutexes, semaphores, PCI config reads, SCSI LUN layouts, and ESAS2R firmware request helpers such as `esas2r_alloc_request`, `esas2r_free_request`, `esas2r_build_ioctl_req`, `esas2r_build_sg_list`, `esas2r_start_request`, `esas2r_process_vda_ioctl`, `esas2r_process_fs_ioctl`, `esas2r_fm_api`, and `esas2r_nvram_write`.

The source also depends on ATTO and CSMI wire structures and constants exposed through included headers: `atto_express_ioctl`, `atto_ioctl`, `atto_csmi`, `atto_ioctl_vda`, `esas2r_flash_img`, `esas2r_ioctl_fs`, status constants, function numbers, and firmware request status values.

## Integration Points

`esas2r_ioctl` is installed in the ESAS2R SCSI host template by `esas2r_main.c`, and `esas2r_ioctl_handler` is also used by the `/proc/scsi/esas2r/ATTOnode` ioctl path. The firmware, FS, VDA, hardware, and NVRAM helpers are called by sysfs binary attributes in `esas2r_main.c`.

Request submission integrates with the common ESAS2R request allocator and completion path. Target lookups for CSMI/HBA address resolution integrate with the target database helpers in `esas2r_targdb.c`. VDA ioctl execution is delegated to `esas2r_vda.c`.

## Risks

The global coherent buffered ioctl buffer is shared across adapters and records the PCI device that allocated it. The semaphore serializes normal use, but adapter removal or multi-adapter lifetime interactions need strict cleanup ordering outside this file.

Several paths wait in loops on wait queues or status fields and ignore interrupted waits, so signal delivery does not necessarily abort a management operation. If firmware does not complete a request, callers can block until another reset path changes state.

Buffer lengths come from user-visible management structures. The code clamps firmware images to 1 MiB and VDA/FS buffers to driver limits, but malformed lengths in CSMI/HBA data can still stress DMA allocation, S/G construction, and structure overlay assumptions.

The HBA and CSMI pass-through paths override request completion callbacks and stash user-command context in request auxiliary fields. Bugs in callback restoration or status translation can report stale status, leak requests, or complete a pass-through with mismatched target/lun data.

## Test and Build Signals

Build signals include valid ioctl signatures against current SCSI host template APIs, no missing ATTO/CSMI structure fields, valid `FIELD_GET` use for PCIe link fields, and no type mismatches in DMA address callbacks.

Runtime validation should cover Express channel enumeration, firmware upload/download status transitions, FS API begin and data commands, VDA ioctl functions, SMP pass-through, CSMI controller/device queries and tunnel commands, HBA adapter info, SCSI pass-through, NVRAM reads/writes, out-of-resource paths, degraded-mode rejection, and concurrent management attempts on the buffered ioctl semaphore.
