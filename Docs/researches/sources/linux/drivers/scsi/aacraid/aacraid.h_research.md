# Research: sources/linux/drivers/scsi/aacraid/aacraid.h

## Purpose
`aacraid.h` is the shared contract for the AAC RAID driver. It defines firmware command numbers, queue layouts, FIB and native HBA packet formats, adapter register maps, ioctl ABI structures, SCSI/container payload structures, adapter state, operation callbacks, feature flags, and cross-file function prototypes.

## Important APIs/Data Structures
The header defines interrupt mode constants, PMC/SRC interrupt bits, maximum queue/vector/target limits, container/native channel mappings, firmware feature bits, communication interface types, and ioctl command numbers. These constants are ABI-sensitive because both firmware commands and user-space management tools depend on them.

Important packet structures include `struct aac_fibhdr`, `struct hw_fib`, `struct fib`, `struct aac_fib_xporthdr`, `union aac_init`, `struct aac_entry`, `struct aac_qhdr`, and `struct aac_queue`. These describe the firmware interface block transport, shared producer/consumer queues, and adapter initialization block revisions.

SCSI and storage command structures include `struct sgmap`, `struct sgmap64`, `struct sgmapraw`, `struct aac_read`, `struct aac_read64`, `struct aac_write`, `struct aac_write64`, `struct aac_raw_io`, `struct aac_raw_io2`, `struct aac_srb`, `struct aac_srb_reply`, `struct aac_synchronize`, `struct aac_power_management`, and container query/commit/name/serial structures. Native HBA mode uses `struct aac_hba_cmd_req`, `struct aac_hba_tm_req`, `struct aac_hba_reset_req`, `struct aac_hba_resp`, and `struct aac_native_hba`.

Adapter state is centralized in `struct aac_dev`. It owns negotiated FIB sizes, DMA regions, queues, locks, management context lists, adapter ops, PCI/scsi host pointers, adapter info blocks, register mappings, command flags, reset state, MSI/MSI-X state, `fsa_dev` logical-container state, SAFW/native HBA maps, and worker objects. `struct adapter_ops` is the indirection layer used by hardware-specific files and by `aachba.c` after capability negotiation.

## Control Flow
The header itself has little executable flow, but it encodes the flow used across the driver. Low-level init code allocates `struct aac_dev`, maps registers using one of the register unions, fills `adapter_ops`, negotiates communication settings, allocates queues/FIBs, then calls the exported discovery and SCSI setup functions. Runtime SCSI commands allocate `struct fib`, fill a firmware payload declared here, send it through `aac_fib_send()` or `aac_hba_send()`, then complete through callbacks.

Inline helpers participate in control decisions. `aac_adapter_check_health()` gates hardware access on PCI error state before calling the hardware health op. `aac_is_src()` identifies PMC SRC devices from PCI IDs. `aac_supports_2T()` checks whether firmware advertises the 64-bit/new-communication option. Rescan helpers schedule or cancel SAFW/native-HBA work.

## Dependencies
The header depends on Linux interrupt, completion, PCI, and SCSI host/command types. It also exposes register access macros that assume Linux MMIO helpers such as `readl()` and `writel()`. Consumers must include or compile with SCSI command-private storage because `aac_priv()` maps `scsi_cmnd` private bytes to `struct aac_cmd_priv`.

The data definitions depend on firmware-defined little-endian layouts, legacy Windows-style ioctl numbering, PMC/SRC register offsets, and Linux DMA/scatter-gather conventions. Many flexible or variable-sized payloads require callers to use negotiated `max_fib_size`, SG table limits, and command-size limits from `struct aac_dev`.

## Integration Points
Every assigned implementation file includes this header. `comminit.c` uses the queue, init-block, interrupt-mode, and adapter-state definitions. `commctrl.c` uses ioctl numbers, FIB context structures, user SRB layouts, HBA info structures, and FIB APIs. `aachba.c` uses almost every storage ABI structure and writes into `struct aac_dev` capability fields and operation callbacks.

Hardware-specific AAC files outside this work item implement the `adapter_ops` functions and register access flows declared here. The SCSI host template integrates through prototypes such as `aac_scsi_cmd()`, `aac_dev_ioctl()`, `aac_get_adapter_info()`, `aac_send_shutdown()`, and adapter initialization functions.

## Risks
This header is a broad ABI boundary. Changing struct layout, field size, endian annotation, command numbers, queue ordering, or ioctl values can break firmware communication or user-space management tools. `struct aac_dev` is shared mutable state across interrupt, ioctl, reset, workqueue, SCSI, and initialization contexts, so lock ownership and field semantics must remain consistent.

Several layouts mix flexible arrays, fixed firmware-size buffers, and native HBA response overlays; size drift can lead to DMA overruns or firmware rejecting commands. Register macros assume the correct union member has been mapped for a given adapter family. Queue constants and enum ordering are documented as matching physical firmware layout, so reordering is unsafe.

## Test/Build Signals
Build signals include all aacraid C files compiling against the header, no type mismatches in exported prototypes, and no sparse/endian warnings for firmware payload fields. ABI-sensitive checks should cover `struct hw_fib`, queue entry sizes, `union aac_init` revisions, ioctl payload sizes, and native HBA command/response sizes.

Runtime signals include successful adapter initialization, correct queue producer/consumer operation, working ioctl compatibility paths, stable FIB allocation/completion, correct SCSI command routing through `adapter_ops`, and no MMIO faults on SA/RX/RKT/SRC register access.
