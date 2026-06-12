# Research: sources/linux/include/linux/parport_pc.h

## Purpose
Provides PC-style parallel-port register offsets, private state, inline I/O helpers, and resource/probe declarations for the `parport_pc` low-level driver.

## Important APIs/Data Structures
Register macros compute DATA, STATUS, CONTROL, EPP, FIFO, CONFIG, and ECONTROL offsets from `struct parport` base fields. `struct parport_pc_private` stores software control register state, writable masks, ECR support, FIFO depth, portword size, DMA buffer, and list linkage. `struct parport_pc_via_data` describes VIA PCI/SuperIO routing registers. Inline helpers read/write data, control, status, IRQ enable, and direction.

## Control Flow
Data writes and reads call `outb()`/`inb()` directly. Control updates flow through `__parport_pc_frob_control()`, which masks writable bits, writes hardware control, and updates the soft copy. Public control helpers mask old-style direction bit use and redirect direction changes to `parport_pc_data_reverse()` or `_forward()`.

## Dependencies
Includes `asm/io.h` and expects parport/UAPI control bit definitions from includers. Debug builds use `printk()` and inspect ECR/DCR/DSR state.

## Integration Points
`parport.h` can map generic parport operations directly to these helpers in PC-only builds. Probe/resource APIs connect legacy, PCI, and PCMCIA discovery to the generic parport core.

## Risks
Direct port I/O has hardware side effects. The soft control copy must remain synchronized with hardware. Deprecated use of bit `0x20` in control writes is still tolerated but logged.

## Test/Build Signals
Build signals include debug and non-debug configurations. Runtime validation covers data/control/status register access, IRQ enable/disable, bidirectional mode switching, DMA resource handling, and probe/unregister paths.
