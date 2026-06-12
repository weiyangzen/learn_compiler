# Research: sources/linux/arch/x86/kernel/early_printk.c

## Purpose
This file implements legacy x86 early console support, providing minimal VGA, I/O-port serial, MMIO serial, and PCI-discovered serial output before the full console and driver subsystems are running.

## Important APIs/data structures
- `early_vga_console` and `early_serial_console`: boot-time `struct console` instances.
- Low-level serial backends `io_serial_in/out` and `mem32_serial_in/out` exposed through static calls.
- Initializers `early_serial_init()`, `early_mmio_serial_init()`, and `early_pci_serial_init()`.
- `early_console_register()` and `setup_early_printk()`: console-registration and boot-parameter handling entry points.

## Control flow
- `early_param("earlyprintk", setup_early_printk)` parses the boot argument and selects a backend such as `vga`, `serial`, `mmio32`, or `pciserial`.
- VGA output writes directly into text memory and scrolls in software.
- Serial setup configures baud/divisor and UART registers either through I/O ports or a remapped MMIO base, with static-call backend switching.
- Once configured, `early_console_register()` registers the chosen console and optionally keeps it active after normal console init.

## Dependencies
- Generic console core, x86 I/O helpers, early ioremap/fixmap, raw PCI config access, USB debug-port helpers, Xen HVC console hooks, and optional kexec debug-port export on x86-64.

## Integration points
- Provides the primary early diagnostic path for boot failures before `printk` has regular consoles.
- Interacts with kexec on x86-64 by exporting the chosen 8250 port when applicable.
- Can coexist or compete with Xen and platform-specific early console choices.

## Risks
- Early console code runs before drivers and resource arbitration; wrong port/MMIO choices can hang or scribble on hardware.
- PCI serial discovery and MMIO mapping are intentionally narrow and may fail silently on unsupported devices.
- The code is legacy-focused and easy to bit-rot because it sits outside normal driver paths.

## Test/build signals
- Runtime validation is immediate: `earlyprintk=` output should appear before normal console initialization.
- Behavior varies with backend choice, `CONFIG_KGDB_KDB`, PCI availability, Xen support, and architecture width.
