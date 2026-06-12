# Research: sources/linux/drivers/misc/c2port/core.c

## Purpose
Provides the generic Silicon Labs C2 two-wire programming core, including low-level bit-banged C2 transactions, flash read/write/erase sysfs ABI, class device registration, and exported client registration functions.

## Important APIs/Data Structures
Exports `c2port_device_register` and `c2port_device_unregister`. Uses `struct c2port_device` and `struct c2port_ops` from `<linux/c2port.h>`. Important sysfs attributes include `name`, `flash_blocks_num`, `flash_block_size`, `flash_size`, `access`, `reset`, `dev_id`, `rev_id`, `flash_access`, `flash_erase`, and binary `flash_data`.

## Control Flow
Module init creates the `c2port` class and attaches attribute groups. Client drivers register devices with required line-control callbacks and flash geometry. Users enable `access`, optionally reset, read IDs, enable `flash_access` with the required key sequence, then read/write the binary flash data file or trigger erase. Low-level functions bit-bang address/data register reads and writes, using strict clock strobes and polling C2 in-busy/out-ready status. Flash operations send C2 commands, poll status, and transfer data in chunks up to 128 bytes.

## Dependencies
Depends on Linux device/class/sysfs infrastructure, IDR allocation, mutexes, spinlocks, delays, local IRQ disabling for timing-sensitive strobes, and client-supplied `c2port_ops`.

## Integration Points
Board/client modules call the exported registration functions to create concrete C2 devices. User space drives programming through sysfs. Flash geometry comes from client ops and is reflected in the binary attribute size callback.

## Risks
C2 bit timing is sensitive: the code disables local IRQs around reset/strobe sequences but still relies on client callbacks being fast. Flash erase and write operations can permanently modify target firmware through sysfs. `access` and `flash_access` gating protects operations, but not from privileged misuse. Poll timeouts are fixed and may not fit all devices.

## Test/Build Signals
Build signal is `CONFIG_C2PORT`. Runtime signals include class creation, device registration logs, readable device/revision IDs when access is enabled, binary flash size matching `blocks_num * block_size`, and timeout or `-EBUSY` errors on failed C2 command status.
