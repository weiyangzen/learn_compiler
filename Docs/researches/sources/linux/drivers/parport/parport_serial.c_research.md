# Research: sources/linux/drivers/parport/parport_serial.c

## Purpose
`parport_serial.c` supports PCI multi-I/O cards that expose serial and parallel ports through one logical PCI function. It bridges the serial 8250 PCI helper and the PC-style parport backend so a single PCI match can register both serial ports and parallel ports from board-specific BAR layouts.

## Important APIs and Data Structures
- `parport_serial_pci_driver` is the module's `struct pci_driver`.
- `parport_serial_pci_tbl` maps supported vendor/device/subsystem IDs to board enum values.
- `struct parport_pc_pci cards[]` describes parallel-port count, BAR pairs, and optional pre/post init hooks for each board type.
- `pci_parport_serial_boards[]` describes the serial side using `struct pciserial_board`.
- `struct parport_serial_private` holds the serial registration handle, copied parport card descriptor, number of parallel ports, and registered `struct parport *` pointers.

## Control Flow
PCI probe allocates private state with `devm_kzalloc()`, enables the PCI device with `pcim_enable_device()`, then calls `parport_register()` followed by `serial_register()`. Parallel registration copies the selected `cards[]` entry, applies any preinit hook such as NetMos port-count discovery, resolves BARs and IRQ vector 0, and calls `parport_pc_probe_port()` for each parallel port. Serial registration delegates to `pciserial_init_ports()` when the serial board entry has ports. If serial registration fails after parallel registration succeeds, the probe unwinds by unregistering all parport ports. Remove first removes serial ports, then unregisters each parallel port.

## Dependencies
The file depends on PCI core APIs, `linux/8250_pci.h` for serial registration, and `linux/parport_pc.h` for `parport_pc_probe_port()` and `parport_pc_unregister_port()`. It requires the board ID definitions used by PCI matching and many vendor/device IDs from PCI headers.

## Integration Points
Parallel-port integration is delegated to `parport_pc.c`, which publishes each port to the parport core. Serial integration is delegated to the 8250 PCI serial helper. Power-management callbacks suspend and resume only the serial side through `pciserial_suspend_ports()` and `pciserial_resume_ports()`, leaving a documented FIXME for parport handling.

## Risks
The largest correctness risk is board-table accuracy: `driver_data` must index both the parallel card table and serial board table consistently. NetMos devices derive parallel-port count from subsystem IDs, so malformed or exceptional IDs require guard logic. Shared IRQ behavior is marked TODO, and the PM path does not suspend/resume parport state. Probe unwinding must unregister only successfully registered ports.

## Test and Build Signals
Build coverage should include `CONFIG_PARPORT_PC`, PCI, and 8250 PCI support. Runtime signals include successful binding to known multi-I/O PCI IDs, expected number of `/dev/ttyS*` and `parportN` devices, correct BAR/IRQ debug messages, clean failure when only one side cannot register, and clean remove/unload. PM testing should note that only serial ports are actively suspended/resumed.
