# Research: sources/linux/drivers/usb/early/ehci-dbgp.c

## Purpose
This file implements a standalone EHCI USB debug-port transport for early printk and optional KGDB. It talks directly to EHCI PCI configuration space, EHCI operational registers, and the EHCI debug port so early boot logging can work without the normal USB host or USB serial stack.

## Important APIs/Data Structures
- `early_dbgp_init()` scans PCI for an EHCI debug capability, maps the MMIO BAR through fixmap, initializes EHCI/debug-port state, and starts the debug device.
- `early_dbgp_console` is the boot console that writes through `early_dbgp_write()`.
- `dbgp_reset_prep()` and `dbgp_external_startup()` integrate with the later USB HCD reset/startup path when USB is enabled.
- KGDB support registers `kgdbdbgp_io_ops` through the `kgdbdbgp` early parameter when `CONFIG_KGDB` is enabled.
- Local state includes EHCI caps/regs/debug pointers, `dbgp_not_safe`, endpoint numbers, PCI BDF in `struct ehci_dev`, and debug-device address `USB_DEBUG_DEVNUM`.

## Control Flow
Early init checks whether early PCI access is allowed, finds the requested EHCI debug port, maps BAR0, computes EHCI caps/regs/debug offsets, applies vendor-specific debug-port selection when needed, performs BIOS handoff, resets/starts EHCI if needed, claims the debug port, finds a connected debug device, assigns address 127, enables USB debug mode, and performs a small write to synchronize toggles.

Console writes are split into 8-byte packets, convert newline to CRLF, program debug port data/address/PID/control registers, and wait for DONE with retry handling for NAK/NYET. If normal EHCI later resets the controller, `dbgp_reset_prep()` marks the port unsafe or releases the claim unless the early console/KGDB transport is still active.

## Dependencies
The file depends on early PCI direct access, fixmap mapping, EHCI register definitions, USB chapter 9 constants, polling helpers, console infrastructure, optional Xen DBGP hooks, optional KGDB, and low-level I/O delay behavior.

## Integration Points
- Boot parameter integration through early printk setup outside this file and `early_param("kgdbdbgp", ...)` for KGDB.
- Integrates with later USB HCD reset/startup through exported DBGP functions when USB is enabled.
- Provides a console named `earlydbg` for early boot logging.

## Risks
- It directly owns controller registers before normal driver probe; incorrect handoff/reset/claim behavior can interfere with EHCI HCD initialization.
- Device unplug or timeout marks `dbgp_not_safe`; continuing to write could otherwise hang early boot.
- The code supports only simple 32-bit MMIO BAR0 debug ports and depends on early PCI being allowed.
- Retry and packet-toggle state are fragile because the EHCI debug port transfers only small packets with explicit PID handling.

## Test/Build Signals
- File comments list important boot test cases: `earlyprintk=dbgp`, `earlyprintk=dbgp,keep`, interaction with `console=ttyUSB0`, and combined VGA/DBGP early printk, both with and without EHCI HCD built in.
- Build signals include `CONFIG_EARLY_PRINTK_DBGP`, optional `CONFIG_USB`, and optional `CONFIG_KGDB`.
- Runtime signals are successful debug-device discovery, debug mode enablement, early console output, and safe transition when the normal EHCI driver starts.
