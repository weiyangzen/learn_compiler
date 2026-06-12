# Research: sources/linux/drivers/scsi/3w-9xxx.h

## Purpose

`3w-9xxx.h` defines the constants, macros, firmware wire structures, ioctl payloads, event structures, and per-controller device-extension state used by `3w-9xxx.c`. It is the hardware/protocol contract for 3ware 9000-series storage controllers and supplies most of the register-level and command-packet layout knowledge used by the driver.

## Important APIs and Data Structures

The header does not export normal functions; its API surface is macros, packed structs, typedefs, and constants consumed by `3w-9xxx.c`.

Important constant groups include controller register bits (`TW_CONTROL_*`, `TW_STATUS_*`), PCI cleanup bits, firmware opcodes (`TW_OP_INIT_CONNECTION`, `TW_OP_GET_PARAM`, `TW_OP_SET_PARAM`, `TW_OP_EXECUTE_SCSI`, `TW_OP_DOWNLOAD_FIRMWARE`, `TW_OP_RESET`), AEN codes, request-state values, compatibility SRL/build constants, queue sizes, limits, ioctl command codes, ioctl status codes, firmware error codes, and supported PCI device IDs.

Important macros include `TW_OPRES_IN`, `TW_OP_OUT`, `TW_OPSGL_IN`, `TW_SGL_OUT`, `TW_SEV_OUT`, `TW_RESID_OUT`, `TW_REQ_LUN_IN`, `TW_LUN_OUT`, register address macros, interrupt-control macros, `TW_SOFT_RESET`, `TW_PRINTK`, `TW_MAX_LUNS`, and `TW_CPU_TO_SGL`.

Important structures include `TW_SG_Entry`, `TW_Command`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Command_Full`, `TW_Initconnect`, `TW_Event`, `TW_Ioctl_Driver_Command`, `TW_Ioctl_Buf_Apache`, `TW_Lock`, `TW_Param_Apache`, `TW_Response_Queue`, `TW_Compatibility_Info`, and `TW_Device_Extension`.

The two message tables, `twa_aen_table` and `twa_error_table`, map firmware event/error codes to printable strings. `twa_aen_severity_table` maps firmware severity codes to text.

## Control Flow

The header shapes control flow indirectly. Register macros are used during probe, reset, interrupt handling, command posting, and shutdown. The status-bit definitions determine whether `3w-9xxx.c` treats an interrupt as attention, command, response, host, or error work.

Command-packet structs determine how `twa_scsiop_execute_scsi`, `twa_get_param`, `twa_initconnection`, AEN reads, and ioctl pass-through construct firmware requests. The `TW_Command_Full` wrapper combines a response/sense header with either the older `TW_Command` packet or the newer Apache packet, allowing the driver to support several 9000-series firmware layouts.

Request-state macros define the lifecycle in the driver's free, pending, posted, completed, and finished queues. Device limits such as `TW_Q_LENGTH`, `TW_APACHE_MAX_SGL_LENGTH`, `TW_ESCALADE_MAX_SGL_LENGTH`, `TW_MAX_SECTORS`, and `TW_MAX_CMDS_PER_LUN` drive SCSI host template values and runtime bounds checks.

## Dependencies

The header assumes Linux kernel integer and endian types such as `u8`, `u32`, `__le16`, `__le32`, `__le64`, `dma_addr_t`, `struct pci_dev`, `struct scsi_cmnd`, `struct Scsi_Host`, `wait_queue_head_t`, `struct mutex`, and `ktime_t` are available before or through its inclusion context. It also assumes MMIO helpers and endian conversion helpers are available for macros used in the C file.

It depends on the 3ware 9000 firmware ABI: command packet byte layout, response id encoding, SGL layout, initconnect result fields, parameter table IDs, and event formats. The DMA address type changes the SGL address typedef and maximum command/SGL geometry.

## Integration Points

`TW_Device_Extension` is the main integration point with `3w-9xxx.c`; it is embedded in `struct Scsi_Host` private storage and passed throughout probe, queueing, interrupt, ioctl, reset, and teardown logic.

Register macros integrate the driver with MMIO hardware access through `readl` and `writel`. Ioctl structures integrate with privileged user-space management tools that send `TW_Ioctl_Buf_Apache` buffers and consume `TW_Event`, `TW_Lock`, and `TW_Compatibility_Info` records.

The firmware compatibility constants integrate with `twa_initconnection` and `twa_check_srl`, allowing the driver to report supported and active firmware SRL/build ranges and adjust behavior such as LUN support.

## Risks

Many structures are firmware wire formats, so field ordering, packing, endian annotations, and array sizes are high-risk. An apparently small layout change can break DMA command submission or corrupt ioctl pass-through data.

Macros evaluate their argument more than once in places and reference fields directly. They are safe only when passed a `TW_Device_Extension *` with a valid mapped `base_addr`. Several interrupt macros perform immediate MMIO writes, so using them outside the correct lock/reset context can change hardware state.

The header defines static tables in a header, which is acceptable for the single C-file inclusion pattern here but would create duplicate storage if included from multiple translation units.

DMA-width-dependent SGL definitions change command size and maximum entries. Any build or architecture change around `CONFIG_ARCH_DMA_ADDR_T_64BIT` can affect firmware-visible layouts and must match controller expectations.

## Test and Build Signals

Build signals include clean compilation of `3w-9xxx.c` with no struct layout, endian, or type mismatch warnings around `TW_Command_Full`, `TW_SG_Entry`, and `TW_Device_Extension`.

Protocol validation signals include successful initconnection, correct firmware/BIOS string reads through GET_PARAM, successful SCSI READ/WRITE with scatter-gather lists at the advertised `sg_tablesize`, correct AEN text/severity reporting, and correct ioctl compatibility data returned to user space.

Cross-architecture testing should include 32-bit and 64-bit DMA address builds, because `twa_addr_t`, `TW_COMMAND_SIZE`, SGL counts, padding, and command queue writes depend on DMA address width.
