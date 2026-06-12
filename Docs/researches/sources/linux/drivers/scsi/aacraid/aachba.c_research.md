# Research: sources/linux/drivers/scsi/aacraid/aachba.c

## Purpose
`aachba.c` is the main SCSI-facing logic for the AAC RAID driver. It discovers logical containers, queries adapter capabilities, translates SCSI block commands into AAC firmware FIBs, emulates selected SCSI inquiry/capacity/mode-sense behavior for RAID volumes, and routes physical-device commands through either legacy SRB passthrough or native HBA IU commands.

## Important APIs/Data Structures
The file exports driver tunables such as `aac_msi`, `aac_commit`, `startup_timeout`, `aif_timeout`, `numacb`, `update_interval`, `check_interval`, `aac_check_reset`, `expose_physicals`, `aac_reset_devices`, and `aac_fib_dump`. These module parameters shape discovery, cache behavior, reset behavior, MSI use, physical exposure, and command limits.

Important entry points are `aac_get_config_status()`, `aac_get_containers()`, `aac_probe_container()`, `aac_setup_safw_adapter()`, `aac_get_adapter_info()`, `aac_scsi_cmd()`, `aac_dev_ioctl()`, and `aac_hba_callback()`. The file also supplies the adapter operation implementations selected at runtime: `aac_read_*()`, `aac_write_*()`, `aac_scsi_32()`, `aac_scsi_64()`, `aac_adapter_hba()`, and scatter-gather builders.

Core data structures come from `aacraid.h`: `struct aac_dev`, `struct fib`, `struct fsa_dev_info`, `struct aac_srb`, `struct aac_raw_io`, `struct aac_raw_io2`, `struct aac_hba_cmd_req`, `struct aac_hba_resp`, `struct aac_ciss_phys_luns_resp`, and `struct aac_ciss_identify_pd`. Local structures include SCSI inquiry/VPD layouts and mode-sense buffers. `dev->fsa_dev[]` is the logical-container cache, while `dev->hba_map[bus][target]` classifies physical targets as RAID members, ARC raw, or native raw devices.

## Control Flow
Adapter bring-up calls `aac_get_config_status()` to ask firmware whether configuration must be committed, then `aac_get_adapter_info()` to fetch base and supplemental capability blocks. `aac_get_adapter_info()` resets the HBA map, asks firmware for bus topology, sets feature flags such as `jbod`, `nondasd_support`, `dac_support`, `raw_io_interface`, and chooses adapter operation callbacks for read/write/bounds/SCSI paths. SAFW adapters then use `aac_setup_safw_adapter()`, which refreshes logical containers, runs CISS REPORT PHYSICAL LUNS, identifies native targets, fills `hba_map`, and sets per-target queue-depth limits.

Container discovery starts in `aac_get_containers()`, which queries the firmware container count, reallocates `dev->fsa_dev` if needed, and probes each container. `_aac_probe_container()` sends VM_NameServe or VM_NameServeAllBlk requests, then `_aac_probe_container1()` may retry with VM_NameServe64, and `_aac_probe_container2()` records block size, identifier, type, capacity, read-only state, readiness sense, and validity. `aac_probe_container()` builds a temporary `scsi_cmnd` to drive this async path synchronously during discovery.

Runtime I/O enters through `aac_scsi_cmd()`. Container-channel commands are handled directly for inquiry, capacity, mode sense, request sense, test unit ready, reservations, start/stop, synchronize cache, and read/write. Reads and writes decode LBA/count from 6/10/12/16-byte CDBs, check bounds, allocate a tagged FIB, and dispatch through the callback selected in `dev->a_ops`. Completion runs through `io_callback()`, which unmaps DMA, translates firmware statuses into SCSI result and sense data, completes the FIB, and finishes the command.

Physical-device commands are routed by `aac_scsi_cmd()` based on `hba_map` and exposure flags. Native raw devices use `aac_send_hba_fib()` and `aac_adapter_hba()`, which build `struct aac_hba_cmd_req` and complete through `aac_hba_callback()`. Other exposed/JBOD/non-DASD devices use SRB passthrough via `aac_send_srb_fib()` and `aac_srb_callback()`.

## Dependencies
This file depends heavily on the Linux SCSI mid-layer (`struct scsi_cmnd`, `scsi_done()`, `scsi_dma_map()`, `scsi_sg_copy_*()`, CDB opcodes, sense buffers, residuals), PCI/DMA APIs, kernel allocation helpers, delayed scanning through state in `aac_dev`, and the FIB transport functions declared in `aacraid.h`. It also depends on firmware command ABIs: ContainerCommand, ContainerCommand64, ContainerRawIo, ContainerRawIo2, ScsiPortCommand, ScsiPortCommand64, RequestAdapterInfo, RequestSupplementAdapterInfo, VM_NameServe, VM_ContainerConfig, CISS/BMIC commands, and native HBA IU response formats.

## Integration Points
`aac_get_adapter_info()` configures `dev->a_ops`, which is later consumed by SCSI command dispatch and lower transport code. `aac_scsi_cmd()` is the primary SCSI host-template command path from the rest of the driver. `aac_dev_ioctl()` handles logical-container ioctls before generic control ioctls in `commctrl.c`. Container and physical discovery updates `dev->fsa_dev` and `dev->hba_map`, which are consumed by scan/rescan logic, ioctl queries, native HBA command construction, and SCSI command routing. Completion callbacks integrate with FIB allocation/completion and the SCSI mid-layer by setting `scsicmd->result`, sense data, and residuals.

## Risks
The file is sensitive to firmware ABI sizing and endian conversion. FIB payload size checks use `BUG_ON()` in several read/write builders, so bad negotiated limits or SG accounting errors can panic the kernel. Several paths assume target IDs index valid `fsa_dev` or `hba_map` entries after earlier range checks. The HBA SG builder adjusts the final segment length and appears especially sensitive to exact byte-count arithmetic. Raw IO2 SG conversion can alter SGL shape under `aac_convert_sgl`; mistakes can produce invalid DMA descriptors.

Asynchronous callbacks rely on `aac_valid_context()` and ownership state in `aac_cmd_priv`; races during reset, device removal, or probe completion can leak or complete commands incorrectly if ownership is wrong. The temporary `scsi_cmnd` used by `aac_probe_container()` spins with `schedule()` until the async callback clears `device`, so missed callback completion would hang discovery. Physical-device exposure and native-HBA fallback depend on `hba_map` freshness; stale maps can route commands to the wrong protocol.

## Test/Build Signals
Build signals include successful compilation with SCSI, PCI, DMA mapping, and all firmware ABI structures from `aacraid.h`. Useful static checks are warnings around packed CISS structures, endian conversions, flexible array sizing, and SG count truncation.

Runtime signals include adapter capability logs from `aac_get_adapter_info()`, container count and probe success, correct INQUIRY/VPD/READ CAPACITY/MODE SENSE responses, successful read/write completions with correct residuals and sense data, working SYNCHRONIZE CACHE and START STOP UNIT behavior, accurate `FSACTL_QUERY_DISK` responses, native physical devices using HBA IU completions, and reset-time commands returning busy instead of hanging.
