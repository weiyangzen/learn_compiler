# Research: sources/linux/drivers/tty/serial/jsm/jsm_driver.c

## Purpose
This file is the PCI and module entry point for the Digi JSM Neo/Classic serial driver. It registers the shared UART driver, matches supported Digi PCI devices, maps board resources, selects board-specific operations, requests interrupts, initializes shared TTY/UART ports, and handles PCI error recovery.

## Important APIs and Data Structures
`jsm_uart_driver` is the shared serial-core driver for `ttyn` devices. `jsm_pci_tbl` lists supported Digi Neo, PCIe Neo, and Classic IDs. `struct jsm_board` instances are allocated per PCI device and populated with BAR ranges, remapped memory, IRQ, max port count, UART spacing, divisor dividend, and `bd_ops`. `jsm_err_handler` supplies PCI AER-style callbacks.

## Control Flow
`jsm_init_module()` registers serial core first, then the PCI driver. `jsm_probe_one()` enables the PCI function, requests regions, allocates a board, assigns a board number and max port count from the PCI ID, selects Classic or Neo resource layout, maps the MMIO BAR, enables Classic local interrupts when needed, requests the board-specific IRQ handler, calls `jsm_tty_init()`, calls `jsm_uart_port_init()`, saves PCI state, and stores driver data. Removal disables Classic local interrupts, removes UART ports, frees IRQ/MMIO/channel queues, releases PCI regions, disables the device, and frees the board. PCI error handling removes UART ports on error, reenables the PCI device on slot reset, and rebuilds UART ports on resume.

## Dependencies
The file depends on PCI core, serial core, module parameters, `jsm.h`, board ops from `jsm_cls.c` and `jsm_neo.c`, and shared TTY code from `jsm_tty.c`.

## Integration Points
It is the only JSM file that registers with PCI and serial core. It connects hardware variants to `jsm_cls_ops` or `jsm_neo_ops`, then delegates port allocation and serial-core registration to shared JSM TTY helpers.

## Risks
Probe error handling notes a leak if `jsm_uart_port_init()` fails after `jsm_tty_init()`. Adapter numbering uses a static counter that is not decremented on removal. Classic interrupt enablement uses I/O BAR writes in addition to MMIO mapping. PCI recovery removes and recreates UART ports but assumes board state and mappings remain valid. Because the UART driver uses dynamic major `0`, userspace naming relies on serial-core registration.

## Test and Build Signals
Build signals include successful linking with `jsm_tty.o`, `jsm_neo.o`, and `jsm_cls.o`. Runtime signals include probe logs identifying Classic/Neo boards, correct `maxports` per PCI ID, IRQ request success, `ttyn` ports appearing, clean removal freeing queues and MMIO, and PCI error recovery restoring ports after slot reset.
