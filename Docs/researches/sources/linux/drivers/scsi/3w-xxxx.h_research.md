# Research: sources/linux/drivers/scsi/3w-xxxx.h

## Purpose

`3w-xxxx.h` is the hardware contract and private data header for the legacy 3ware Storage Controller SCSI driver. It defines the controller register layout, firmware command packet formats, asynchronous event text, sense-code translation table, queue sizes, ioctl payloads, and the per-adapter state structure used by the companion implementation.

The file is not an implementation unit by itself. Its value is that it centralizes the constants and packed wire formats needed to translate Linux SCSI commands and character-device ioctls into 3ware firmware requests.

## Important APIs and Data Structures

- `tw_aen_string[]` maps 3ware asynchronous event notification codes to printable status, warning, or error strings. Important codes include soft reset, unit degraded, rebuild events, SMART failures, ATA port timeout, drive errors, and SBUF integrity failures.
- `tw_sense_table[][4]` translates controller or ATA error signatures into SCSI sense-key, ASC, and ASCQ tuples. This is used to present firmware or disk errors through standard SCSI error reporting.
- Register helper macros compute controller I/O register addresses from `TW_Device_Extension.base_addr`: `TW_CONTROL_REG_ADDR`, `TW_STATUS_REG_ADDR`, `TW_COMMAND_QUEUE_REG_ADDR`, and `TW_RESPONSE_QUEUE_REG_ADDR`.
- Interrupt and reset macros perform port I/O through `outl()`, including `TW_CLEAR_ALL_INTERRUPTS`, `TW_ENABLE_AND_CLEAR_INTERRUPTS`, `TW_DISABLE_INTERRUPTS`, `TW_MASK_COMMAND_INTERRUPT`, and `TW_SOFT_RESET`.
- `TW_Command` is the packed firmware command packet. It carries opcode, request id, unit/host id, status, flags, count fields, and command-specific payloads for normal I/O, parameter commands, init connection, and miniport version ioctl data.
- `TW_SG_Entry` is the controller scatter/gather descriptor with 32-bit address and length fields.
- `TW_Passthru` is the packed ATA pass-through command structure with ATA taskfile fields and a smaller SGL limit.
- `TW_Ioctl`, `TW_New_Ioctl`, and `TW_Param` define legacy and newer ioctl parameter layouts.
- `TW_Response_Queue` represents response queue values and response ids.
- `TW_Device_Extension` is the driver-private adapter state. It stores I/O base, command and alignment buffers, PCI and SCSI host pointers, SCSI command slots, free and pending queues, command states, request counters, AEN queue state, ioctl lock/wait queue, reset flags, and active character-device request id.

## Control Flow

The header describes the data path expected by the implementation:

1. The driver allocates command packets, alignment buffers, and per-request bookkeeping indexed by request id up to `TW_Q_LENGTH`.
2. A request is taken from `free_queue`, encoded into a `TW_Command` or `TW_Passthru`, and pointed at a scatter/gather list.
3. The command packet physical address or request id is posted to the command queue register.
4. Interrupt handling reads the status and response queue registers, extracts response ids with `TW_RESID_OUT`, and updates `TW_Device_Extension.state[]`.
5. AEN handling stores event codes in `aen_queue` and uses `tw_aen_string[]` for user/kernel messages.
6. Error completion can use `tw_sense_table` to synthesize SCSI sense data from controller status.

The header also encodes special flows for initialization (`TW_OP_INIT_CONNECTION`), firmware parameter get/set, cache flush, AEN listen, normal read/write/verify, and ioctl/ATA pass-through commands.

## Dependencies

- Includes `linux/types.h` for fixed-width Linux integer aliases.
- Uses kernel and SCSI types without including all of their declarations directly: `struct pci_dev`, `struct scsi_cmnd`, `struct Scsi_Host`, `struct mutex`, and `wait_queue_head_t`.
- Register macros depend on port I/O helpers such as `outl()`.
- Time constants depend on `HZ`.
- The structures assume 32-bit controller DMA addresses in command packets and SGL entries.

## Integration Points

- The Linux SCSI midlayer interacts through `struct scsi_cmnd *srb[TW_Q_LENGTH]` and `struct Scsi_Host *host` in `TW_Device_Extension`.
- PCI integration is represented by `struct pci_dev *tw_pci_dev`, vendor/device IDs, and PCI status clearing constants.
- Character-device ioctl paths coordinate through `ioctl_lock`, `ioctl_wqueue`, `chrdev_request_id`, and `TW_New_Ioctl`.
- Firmware interaction is through the command queue and response queue registers plus the command packet opcodes and packed payloads.
- AEN integration provides human-readable kernel/user diagnostics for controller events.

## Risks

- The command and ioctl structures are packed hardware ABI. Any field layout, alignment, or width change can break firmware communication.
- DMA addresses in SGL and command structures are 32-bit `u32` or `unsigned long` fields; portability depends on the implementation's DMA mapping constraints.
- The interrupt helper macros directly write control bits to hardware and must be used in the correct ordering, especially around reset and queue errors.
- `tw_aen_string[]` and `tw_sense_table` are static definitions in a header; including this header in multiple implementation files would create separate internal copies.
- Queue indices are byte-sized in several places, while `TW_Q_LENGTH` is 256. Wrap-around behavior is intentional but fragile if queue size changes.
- The ioctl structure uses a flexible trailing buffer and fixed 508-byte padding; size validation is required in userspace-copying code.

## Test and Build Signals

- Build coverage should come from compiling the 3ware SCSI driver that includes this header, with attention to packed-structure warnings, missing declarations, and DMA address truncation warnings.
- Runtime signals include successful PCI probe, soft reset completion, init connection, command posting/completion, AEN reads, and ioctl timeout behavior.
- Error-path validation should exercise queue full, controller status errors, AEN queue empty/full, ATA pass-through, and synthesized sense data.
- ABI-sensitive tests should verify `sizeof(TW_Command)` remains one 512-byte sector and that packed ioctl layouts match the expected userspace interface.
