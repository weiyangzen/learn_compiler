# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas.h

## Purpose

`megaraid_sas.h` is the shared interface contract for the Linux MegaRAID SAS driver. It defines the PCI device IDs, firmware command opcodes, direct-command numbers, controller state bits, interrupt/register layouts, packed firmware message frames, management ioctl ABI, driver-owned command state, adapter instance state, and cross-file function prototypes used by the MegaRAID SAS core and Fusion paths. The header is intentionally dense because it bridges three boundaries at once: Linux SCSI/block infrastructure, PCI/MMIO hardware registers, and Broadcom/LSI MegaRAID firmware wire formats.

The file advertises driver metadata through `MEGASAS_VERSION` and `MEGASAS_RELDATE`, then builds up from low-level MFI firmware protocol definitions to driver runtime state such as `struct megasas_instance`. It is not an implementation file, but changes here can alter the binary layout sent to firmware, the userspace ioctl ABI, and the expectations of multiple `.c` compilation units.

## Important APIs and Data Structures

The firmware command namespace starts with `enum MFI_CMD_OP`, which names the command kinds carried in message frames: initialization, logical-drive read/write, logical-drive SCSI I/O, physical-drive SCSI I/O, direct commands, abort, SMP, STP, NVMe, and toolbox commands. `enum MFI_STAT` defines firmware completion status values, while the `MR_DCMD_*` constants identify direct commands for controller info, logical and physical drive lists, cache flush, shutdown, event handling, crash dump parameters, and physical-drive info.

Firmware and adapter state are represented by `MFI_STATE_*`, reset/init flags such as `MFI_INIT_READY`, `MFI_INIT_ABORT`, `MFI_INIT_CLEAR_HANDSHAKE`, and interrupt/status constants such as `MFI_INTR_FLAG_REPLY_MESSAGE`, `MFI_REPLY_*_MESSAGE_INTERRUPT`, and `MR_MAX_REPLY_QUEUES_*`. These values are consumed by code that reads/writes adapter registers and waits for firmware transitions.

The main firmware data records are packed structs and unions. `struct MR_PD_INFO`, `struct MR_PD_ADDRESS`, `struct MR_PD_LIST`, and `struct megasas_pd_list` describe physical drives, states, SAS addresses, progress, error counters, security, media type, queue-related properties, and host-visible mapping. `union MR_LD_REF`, `struct MR_LD_LIST`, and `struct MR_LD_TARGETID_LIST` describe logical drives and target IDs. `struct MR_HOST_DEVICE_LIST` and `struct MR_HOST_DEVICE_LIST_ENTRY` model firmware-exposed host device lists with a flexible counted array.

Controller discovery uses `struct megasas_ctrl_prop` for mutable controller properties and `struct megasas_ctrl_info` for a large firmware-provided capability block. `megasas_ctrl_info` includes PCI IDs, host/backend interface flags, firmware image component data, counts and limits, RAID-level support, adapter operation capabilities, power/security/JBOD/NVMe/crash-dump feature bits, SR-IOV metadata, timeout limits, and extension/padding fields. Many of its fields are explicitly endian-sensitive bitfields, making it part of the firmware ABI rather than ordinary driver-private state.

MMIO and message-frame layouts are centered on `struct megasas_register_set`, `struct megasas_header`, SGE types (`megasas_sge32`, `megasas_sge64`, `megasas_sge_skinny`), and the command frames `megasas_init_frame`, `megasas_io_frame`, `megasas_pthru_frame`, `megasas_dcmd_frame`, `megasas_abort_frame`, `megasas_smp_frame`, and `megasas_stp_frame`. `union megasas_frame` overlays these frame types with `raw_bytes[64]`, matching the fixed MFI frame size.

Driver runtime state is consolidated in `struct megasas_instance`. It owns DMA buffers and handles for queues, controller info, drive lists, target properties, event details, crash dump buffers, reply queues, register mappings, command pools, lock primitives, work items, timers, interrupt contexts, reset state, SCSI host linkage, SR-IOV heartbeat memory, RAID map identifiers, device lists, queue-depth limits, feature flags, and optional debugfs dentries. `struct megasas_cmd` represents a driver command wrapper around a firmware frame, sense buffer, SCSI command pointer, pool linkage, and command context. `struct megasas_cmd_priv` is the per-SCSI-command private data accessed by the inline `megasas_priv()`.

The adapter operation table `struct megasas_instance_template` is the internal polymorphic API for hardware generation differences. It supplies function pointers for firing commands, enabling/disabling and clearing interrupts, reading firmware status, adapter reset checks, ISR service, tasklet handling, adapter initialization, SCSI command build/issue, and direct-command issue.

Userspace management ABI appears through `struct megasas_iocpacket`, `struct compat_megasas_iocpacket`, `struct megasas_aen`, and ioctl numbers `MEGASAS_IOC_FIRMWARE32`, `MEGASAS_IOC_FIRMWARE`, and `MEGASAS_IOC_GET_AEN`. These expose firmware frames, scatter-gather vectors, sense offsets, and asynchronous event notification parameters to management tools.

The end of the file declares cross-file APIs for RAID-map lookup and fast-path context building (`MR_BuildRaidContext`, `MR_TargetIdToLdGet`, `MR_LdRaidGet`, `MR_ArPdGet`, `MR_LdSpanArrayGet`, `MR_PdDevHandleGet`, `MR_GetLDTgtId`), load balancing, controller info retrieval, PD sequence synchronization, target property handling, crash dump setup, command return/issue helpers, JBOD mapping, device property updates, Fusion reset/task-management operations, watchdog lifecycle, DMA setup, adapter reset wait, IRQ polling, MMIO reads, command allocation, queue-depth restoration, SR-IOV heartbeat, debugfs lifecycle, and blk-mq polling.

## Control Flow

This header does not execute control flow itself, aside from the simple inline `megasas_priv()` wrapper around `scsi_cmd_priv()`. Instead, it defines the state machines and data paths that implementation files follow.

Initialization flow is implied by the MFI state and frame definitions: driver code reads firmware state from adapter registers, sends reset or init flags through inbound registers when required, allocates reply queues and producer/consumer indices, fills `struct megasas_init_frame` and `struct megasas_init_queue_info`, and posts the frame through a generation-specific `fire_cmd` method from `megasas_instance_template`.

Normal I/O flow is represented by SCSI commands being classified with `enum MR_SCSI_CMD_TYPE`, mapped through target-index macros, wrapped in `struct megasas_cmd`, and encoded as one of the MFI frame variants. Logical-drive I/O uses `megasas_io_frame`; pass-through and physical-device operations use `megasas_pthru_frame`; management direct commands use `megasas_dcmd_frame`; abort and transport commands use the abort/SMP/STP frames. Completion status returns through frame headers and reply queues, with interrupt handling routed through the template callbacks and `struct megasas_irq_context`.

Management and event flow is defined by event class/locale enums, `struct megasas_evt_log_info`, `struct megasas_evt_detail`, and AEN ioctl structures. Driver code can request event information from firmware using `MR_DCMD_CTRL_EVENT_*`, store event detail in DMA-backed buffers from `megasas_instance`, and notify userspace through the management ioctl path.

Reset and recovery flow is encoded through timeout constants, OCR cause enums, adapter reset states, `adprecovery`, `reset_mutex`, heartbeat timers, and reset-related prototypes such as `megasas_adp_reset_wait_for_ready()`, `megasas_reset_fusion()`, and `megaraid_sas_kill_hba()`. SR-IOV paths are signaled by VF heartbeat timing constants, VF affiliation records, requestor IDs, and heartbeat host memory.

Fast-path/Fusion I/O flow is visible through prototypes and state fields rather than full type definitions. RAID map IDs, PD sequence map IDs, load-balance information, Fusion command return helpers, and RAID context builders indicate that other files translate SCSI requests into firmware-native RAID contexts using map data declared elsewhere.

## Dependencies

The only explicit include in this file is `<scsi/scsi_cmnd.h>`, but the declarations depend on many Linux kernel types and macros expected from the driver compilation context: fixed-width kernel integer types, little-endian annotations (`__le16`, `__le32`, `__le64`), DMA types, PCI/SCSI types, `struct Scsi_Host`, `struct scsi_device`, `struct queue_limits`, `struct pci_dev`, locking and atomic primitives, workqueues, timers, tasklets, IRQ polling, debugfs dentries, `DECLARE_FLEX_ARRAY`, `__packed`, `__iomem`, ioctl macros, `struct iovec`, and `struct compat_iovec`.

Several referenced MegaRAID/Fusion structures are not defined in this header: `struct IO_REQUEST_INFO`, `struct RAID_CONTEXT`, `struct MR_DRV_RAID_MAP_ALL`, `struct MR_LD_RAID`, `struct LD_LOAD_BALANCE_INFO`, `struct MR_SNAPDUMP_PROPERTIES`, and `struct megasas_cmd_fusion`. They are forward-used in prototypes or fields, so including implementation files must obtain their definitions from other MegaRAID headers before dereferencing them.

The header is coupled to firmware byte layout through `__attribute__((packed))`, `__packed`, fixed array sizes, explicit offsets in comments, and endian-dependent bitfield ordering guarded by `__BIG_ENDIAN_BITFIELD`. It also depends on firmware-defined limits such as `MAX_LOGICAL_DRIVES`, `MAX_LOGICAL_DRIVES_EXT`, and `MEGASAS_MAX_PD`, some of which are referenced before or outside the visible definitions in this file.

## Integration Points

The SCSI mid-layer integration points are `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, queue-limit updates, task abort/target reset callbacks, queue-depth restoration, blk-mq polling, and per-command private data through `megasas_priv()`. Macros such as `MEGASAS_TARGET_ID`, `MEGASAS_IS_LOGICAL`, `MEGASAS_DEV_INDEX`, and `MEGASAS_PD_INDEX` encode how SCSI channel/id tuples map into MegaRAID target IDs and physical-drive slots.

The PCI/MMIO integration points are the PCI device ID constants, `struct megasas_register_set`, interrupt masks, outbound/inbound register fields, reply queue registers, and the `megasas_readl()` prototype. Generation-specific hardware behavior is abstracted through `struct megasas_instance_template` and `enum MR_ADAPTER_TYPE`.

The firmware integration points are the MFI frame union, direct-command opcodes, controller/drive/list structures, event detail structures, init queue info, crash dump state, snapdump property pointer, heartbeat memory, and RAID-map helper prototypes. These definitions are the driver-side representation of firmware contracts and must remain layout-compatible with firmware.

The userspace management integration points are `MEGASAS_IOC_FIRMWARE`, `MEGASAS_IOC_FIRMWARE32`, `MEGASAS_IOC_GET_AEN`, `struct megasas_mgmt_info`, and the ioctl packet/AEN structures. Management utilities can send raw firmware frames and subscribe to events through this ABI.

The optional diagnostics integration point is guarded by `CONFIG_DEBUG_FS`, adding debugfs dentries to `struct megasas_instance` and declaring debugfs setup/teardown functions.

## Risks

The highest-risk area is binary layout compatibility. Many structs are sent to or filled by firmware, use packed layout, contain endian-sensitive bitfields, or have fixed offsets documented in comments. Reordering fields, changing integer types, removing padding, or altering packing can silently break hardware communication.

The ioctl structures are userspace ABI. Changes to `struct megasas_iocpacket`, `struct compat_megasas_iocpacket`, `struct megasas_aen`, or the ioctl numbers can break existing management applications or 32-bit compatibility.

Bitfield definitions appear in both big-endian and little-endian variants. Any new feature bit must be added consistently on both sides and validated against firmware documentation, or capability detection will be inverted or shifted on some architectures.

`struct megasas_instance` is a broad shared state object with concurrency-sensitive members: spinlocks, mutexes, atomics, work items, timers, DMA pointers, interrupt contexts, reset state, and command pools. Adding or reusing fields without clear ownership can introduce races across ISR, tasklet, workqueue, SCSI error handler, ioctl, and reset paths.

Several constants bound queue depth, command reservation, MSI-X vectors, logical/physical device counts, and DMA frame sizes. Incorrect changes can overrun firmware queues, starve internal commands, expose invalid SCSI targets, or allocate buffers too small for firmware responses.

The header references external Fusion/RAID-map types at the prototype boundary. Because those definitions are outside this file, mismatched include ordering or incompatible declarations could produce build failures or, worse, inconsistent assumptions between compilation units.

## Test and Build Signals

A basic build signal is successful compilation of the MegaRAID SAS driver with this header included by all relevant implementation files. Because this is a kernel header, useful compile coverage should include configurations with and without `CONFIG_DEBUG_FS`, with 32-bit compatibility ioctl support where applicable, and on both little-endian and big-endian bitfield builds if the architecture matrix permits it.

Layout-sensitive changes should be guarded by compile-time size and offset checks where available, especially for firmware-visible records such as MFI frames, controller info, physical-drive info, host-device lists, init queue info, ioctl packets, and register maps. The existing `union megasas_frame` fixed `raw_bytes[64]` member is an important signal that MFI frame variants are expected to fit the firmware frame size.

Runtime validation signals include successful adapter probe, firmware state transition to ready/operational, command pool allocation, MSI-X or legacy interrupt setup, logical and physical drive discovery, controller info DCMD completion, SCSI I/O completion, event notification, reset/OCR handling, SR-IOV heartbeat behavior when enabled, and management ioctl operation.

Feature-specific test signals include NVMe pass-through support, JBOD and system-PD mapping, crash dump/snapdump parameter setup, target property retrieval, queue-depth updates, Fusion watchdog start/stop, blk-mq polling, and debugfs creation/destruction. For riskier layout or capability-bit changes, hardware or firmware-emulator testing is needed because ordinary compilation cannot prove that firmware interprets the packed records correctly.
