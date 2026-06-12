# Research: sources/linux/include/linux/console.h

## Purpose
Defines the virtual terminal console switch interface and the printk console device interface, including legacy consoles and non-blocking console (`nbcon`) support.

## Important APIs/Data Structures
`struct consw` is the VT rendering callback table for clear, putc/putcs, cursor, scroll, switch, blank, font, resize, palette, and region operations. `enum cons_flags` describes printk console state such as `CON_ENABLED`, `CON_BOOT`, `CON_SUSPENDED`, and `CON_NBCON`. `struct console` is the primary printk console descriptor with legacy `write`, device/setup/exit/match callbacks, sequence tracking, flags, private data, list linkage, and nbcon callbacks/state. Nbcon support uses `struct nbcon_state`, `enum nbcon_prio`, `struct nbcon_context`, and `struct nbcon_write_context`.

## Control Flow
VT drivers bind through `consw` and takeover/unregister helpers. Printk consoles are registered into `console_list`, then used by printk paths if `console_is_usable()` accepts their flags, callbacks, CPU-online status, and nbcon capabilities. Nbcon write callbacks acquire console ownership by priority and mark unsafe hardware sections to manage takeover behavior.

## Dependencies
The header depends on atomics, bits, IRQ work, RCU hlist/SRCU patterns, rcuwait, SMP CPU state, VESA blanking, TTY types, printk buffers, and lockdep/debug-lock config.

## Integration Points
It connects VT, VGA/dummy/newport consoles, printk registration, `/dev/console`, early consoles, braille consoles, console sysfs notification, panic flushing, PM suspend/resume, and dummy console deferred takeover notifications.

## Risks
Console locking is subtle: registered-console flags must be read under console SRCU or written under the console list lock. Nbcon callbacks must honor ownership loss and unsafe regions, especially in panic/NMI contexts. Calling console output on offline CPUs without `CON_ANYTIME` can break per-CPU assumptions.

## Test/Build Signals
Build with `CONFIG_PRINTK`, `CONFIG_VT`, `CONFIG_TTY`, lockdep, and without each optional feature. Runtime signals include console registration/unregistration, boot-console handoff, panic flushing, suspend/resume, nbcon emergency output, and warning-free SRCU/list-lock assertions.
