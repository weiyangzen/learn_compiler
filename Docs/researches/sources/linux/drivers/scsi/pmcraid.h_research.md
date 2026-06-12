# Research: sources/linux/drivers/scsi/pmcraid.h

## Purpose
`pmcraid.h` is the firmware contract and internal state header for the PMC Sierra MaxRAID driver. It defines driver identity, hardware limits, firmware CDB opcodes, IOASC status values, DMA-visible command/response structures, resource/configuration table formats, async notification payloads, per-adapter state, SCSI resource state, and the one driver ioctl ABI.

## Important APIs/Data Structures
- Driver constants include `PMCRAID_DRIVER_NAME`, `PMCRAID_DEVFILE`, `PMCRAID_DRIVER_VERSION`, adapter limits, command pool sizes, queue sizes, IOADL limits, alignment requirements, and SCSI topology limits.
- Firmware command opcodes include query resource/config, identify HRRQ, abort/cancel, HCAM, shutdown, set supported devices, reset device, and write-buffer mode constants.
- IOASC macros split status into sense key, ASC, ASCQ, and SCSI status; `pmcraid_ioasc_error_table[]` maps important IOASC values to log levels and messages.
- DMA-visible structs include `pmcraid_ioarcb`, `pmcraid_ioadl_desc`, `pmcraid_ioasa`, `pmcraid_control_block`, `pmcraid_config_table`, `pmcraid_hcam_*`, and `pmcraid_hostrcb`.
- Runtime structs include `pmcraid_cmd`, `pmcraid_instance`, `pmcraid_resource_entry`, `pmcraid_interrupts`, `pmcraid_isr_param`, and `pmcraid_sglist`.
- User ABI elements include `pmcraid_ioctl_header`, `PMCRAID_IOCTL_SIGNATURE`, `PMCRAID_DRIVER_IOCTL`, `DRV_IOCTL()`, `_ARGSIZE()`, and `PMCRAID_IOCTL_RESET_ADAPTER`.

## Control Flow
This header has no executable control flow beyond macros and static data, but it shapes every major flow in `pmcraid.c`. Queuecommand fills `pmcraid_ioarcb` and `pmcraid_ioadl_desc` fields, firmware completion populates `pmcraid_ioasa`, interrupt/tasklet code uses HRRQ response-handle macros, reset code tracks `IOA_STATE_*` and shutdown values inside `pmcraid_instance`, and resource scanning uses config-table/resource macros to decide which devices reach the SCSI mid-layer.

## Dependencies
- Kernel core headers provide types, completions, lists, cdev support, connector/netlink declarations, and generic netlink structures.
- SCSI headers provide CDB opcode constants, `struct scsi_cmnd`, and SCSI status/sense concepts used by IOASC conversion macros.
- The header is tightly coupled to firmware endianness and packed/aligned layout requirements; many structs contain `__le*` fields and explicit alignment attributes.

## Integration Points
- `pmcraid.c` includes this file as its authoritative local interface.
- SCSI command paths consume `SCSI_CMD_TYPE()` and `IS_SCSI_READ_WRITE()` to classify read/write error counters.
- PCI probe uses vendor/device IDs and chip-register layout data.
- User-space management tools must format ioctl buffers with `pmcraid_ioctl_header` and the `PMCRAID` signature.
- Generic netlink AEN payloads use `pmcraid_aen_msg` and `pmcraid_state_msg` layouts.

## Risks
- Layout drift is high risk because firmware DMA structures are packed, aligned, endian-sensitive, and shared implicitly with the adapter.
- `pmcraid_ioasc_error_table[]` is a static definition in a header, so inclusion from multiple C files would create separate copies; this file is intended for the driver implementation rather than broad inclusion.
- The header encodes firmware-version differences, especially VSET target selection and config-table entry size, which can break discovery if interpreted incorrectly.
- The ioctl ABI is small but fixed; changing signature, command numbers, or header size would break management tools.

## Test/Build Signals
- Compile-time signals include successful type checking of packed DMA structures, IOCTL macro expansion, SCSI opcode references, and netlink/cdev declarations.
- Runtime validation is indirect: successful adapter bring-up, correct resource discovery, command completion, IOASC decoding, and ioctl reset behavior demonstrate that the header's constants and layouts match the implementation and firmware.
