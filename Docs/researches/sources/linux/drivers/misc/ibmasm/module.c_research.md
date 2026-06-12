# Research: sources/linux/drivers/misc/ibmasm/module.c

## Purpose
Implements IBM ASM module initialization, PCI probe/remove, and top-level service processor setup/teardown.

## Important APIs/Data Structures
Key functions are `ibmasm_init_one()`, `ibmasm_remove_one()`, `ibmasm_init()`, and `ibmasm_exit()`. It uses `struct service_processor`, PCI ID table for IBM RSA (`VENDORID_IBM`, `DEVICEID_RSA`), and the module parameter `ibmasm_debug`.

## Control Flow
Module init registers the PCI driver, registers ibmasmfs, installs the panic notifier, and logs load. Probe enables PCI, requests regions, enables bus mastering, allocates and initializes `service_processor`, initializes event and heartbeat state, maps BAR0, requests the shared IRQ, enables SP interrupts, initializes remote input, sends driver VPD and OS-up dot commands, adds the SP to ibmasmfs, and registers UART. Removal unregisters UART, sends OS-down, exits heartbeat, disables interrupts, frees IRQ, removes remote input, unmaps BAR0, frees event state and SP memory, releases PCI regions, and disables the device.

## Dependencies
Depends on PCI, allocation, `ibmasm.h`, `lowlevel.h`, `remote.h`, command/dot-command/event/heartbeat/ibmasmfs subsystems, and optional UART support.

## Integration Points
This file coordinates every IBM ASM subsystem. It is the only file that binds hardware discovery to the shared `service_processor` object and makes it available to ibmasmfs.

## Risks
Probe error labels must unwind exactly the resources already initialized. `ibmasmfs_register()` occurs after PCI driver registration, while `ibmasmfs_add_sp()` occurs during probe; timing affects mounts. Removal does not explicitly remove the SP from the global ibmasmfs list.

## Test/Build Signals
Runtime signals include module load log, successful PCI probe, VPD/OS-up responses, ibmasmfs service-processor directory creation, remote input registration, optional UART registration, and clean remove with OS-down response.
