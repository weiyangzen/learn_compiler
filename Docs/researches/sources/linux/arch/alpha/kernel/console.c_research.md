# Research: sources/linux/arch/alpha/kernel/console.c

## Purpose
Finds the VGA hose for Alpha systems with multiple PCI hoses and retargets the VGA console to the selected hose.

## Important APIs/Data Structures
- Key callable entry points: `default_vga_hose_select, locate_and_init_vga, find_console_vga_hose`.
- Important data structures: `pci_controller, pci_dev`.

## Control Flow
- Primary runtime entry points are `default_vga_hose_select, locate_and_init_vga, find_console_vga_hose`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.

## Dependencies
- Includes `linux/pci.h`.
- Includes `linux/init.h`.
- Includes `linux/tty.h`.
- Includes `linux/console.h`.
- Includes `linux/vt.h`.
- Includes `asm/vga.h`.
- Includes `asm/machvec.h`.
- Includes `pci_impl.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.
- Bridges PCI hose discovery with the console core by switching `pci_vga_hose` and invoking `do_take_over_console`.

## Risks
- Callers rely on low-level helpers like `default_vga_hose_select, locate_and_init_vga, find_console_vga_hose` behaving exactly as documented by Alpha conventions.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
