# Research: sources/linux/drivers/input/serio/gscps2.c

## Purpose
Implements the HP GSC PS/2 keyboard/mouse port driver for PA-RISC workstations. It exposes LASI/DINO GSC PS/2 ports as serio ports and handles their shared interrupt behavior.

## Important APIs/Data Structures
`struct gscps2port` stores list linkage, PA-RISC device, serio port, spinlock, MMIO address, circular software buffer indexes, buffered data/status entries, and hardware port ID. Helper routines include `wait_TBE()`, `gscps2_flush()`, `gscps2_writeb_output()`, `gscps2_enable()`, `gscps2_reset()`, `gscps2_read_data()`, and `gscps2_report_data()`.

## Control Flow
Module init registers a PA-RISC driver. Probe validates IRQ, applies DINO offset when needed, allocates state/serio port, maps MMIO, resets the port, reads the hardware ID, requests the shared IRQ, validates keyboard/mouse ID, registers the serio port, and appends it to the global port list. Open resets and enables the port, then services pending data. The shared interrupt first reads pending data from every port under lock, then reports buffered bytes to serio, restarting early if a composite interrupt appears during reporting. Write waits for transmit-buffer empty, writes a byte under lock, delays, and manually services pending input. Close disables the port. Remove unregisters the port, frees IRQ, flushes, unlinks, unmaps, and frees memory.

## Dependencies
Depends on PA-RISC device APIs, shared IRQs, MMIO byte access, spinlocks, delays, the serio core, and module init/exit registration. Build inclusion is controlled by `CONFIG_SERIO_GSCPS2`.

## Integration Points
The PA-RISC device table matches LASI PS/2 and optionally DINO PS/2. Registered serio ports are named by detected keyboard/mouse ID and consumed by standard PS/2 input drivers.

## Risks
Keyboard and mouse ports share interrupt state, so the two-phase read-then-report strategy is essential; regressions can block transmit or lose data. The software buffer is small (`BUFFER_SIZE` 0x0f) and index handling must stay correct. Some memory-region release code is disabled with `#if 0`, while one failure path still calls `release_mem_region()`.

## Test/Build Signals
Build signals include `module_init(gscps2_init)`, PA-RISC device table, and `gscps2.o` mapping from `CONFIG_SERIO_GSCPS2`. Runtime tests should verify LASI ID detection, shared IRQ behavior with two ports, write timing, timeout/parity flag propagation, open/close enablement, and remove cleanup.
