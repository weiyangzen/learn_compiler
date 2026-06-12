# Research: sources/linux/include/linux/pds/pds_core_if.h

## Purpose
Defines the low-level PDS core PCI/device-command ABI: device IDs, BAR layout, devcmd opcodes, status codes, identity records, firmware-update commands, SR-IOV VF management, and BAR0 register maps.

## Important APIs/Data Structures
Key constants identify PDS PCI devices and BAR offsets. `enum pds_core_cmd_opcode` and `enum pds_core_status_code` define the device-command protocol. `pds_core_drv_identity` and `pds_core_dev_identity` describe driver/device capabilities. Device-command payloads include identify, reset, init, firmware download/control, VF set/get/control commands, and their completions. `union pds_core_dev_cmd` and `union pds_core_dev_comp` overlay the fixed 64-byte command and 16-byte completion areas. `pds_core_dev_info_regs`, `pds_core_dev_cmd_regs`, and `pds_core_dev_regs` describe the BAR0 memory map.

## Control Flow
Drivers map BAR0, read `pds_core_dev_info_regs`, serialize access to `pds_core_dev_cmd_regs`, populate `cmd` and optional `data`, ring `doorbell`, then poll `done` for completion. Init passes AdminQ, completion, NotifyQ, and interrupt metadata; identify and firmware-list operations use the large `data` area for side payloads.

## Dependencies
The ABI uses Linux fixed-width and little-endian types plus PCI IDs. It is consumed by PDS core code and by AdminQ definitions in `pds_adminq.h`.

## Integration Points
This is the firmware-facing register ABI beneath the higher AdminQ layer. SR-IOV management, firmware update, and device initialization all converge on this devcmd layout.

## Risks
Register layout and union size changes are ABI-sensitive. Firmware command status codes are shared with AdminQ completions, so new errors must be handled consistently. The devcmd interface must be locked while preparing/reading data, as documented for identify/init paths. VF attribute unions require careful attr-specific interpretation.

## Test/Build Signals
`static_assert()` checks verify command, completion, info, command-register, and whole BAR0 register sizes. Hardware or emulation tests should cover identify, init, reset, firmware control, and VF attribute round trips.
