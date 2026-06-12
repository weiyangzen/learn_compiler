# Research: sources/linux/lib/logic_pio.c

## Purpose
This file implements logical port I/O translation for systems where CPU-visible PIO tokens may map either to normal MMIO-backed I/O space or indirect host-specific operations.

## Important APIs/Data Structures
- `io_range_list` and `io_range_mutex` track registered `struct logic_pio_hwaddr` ranges.
- `logic_pio_register_range()` assigns logical PIO windows and registers a host range.
- `logic_pio_unregister_range()`, `find_io_range_by_fwnode()`, and internal `find_io_range()` manage lookup and removal.
- `logic_pio_to_hwaddr()`, `logic_pio_trans_hwaddr()`, and `logic_pio_trans_cpuaddr()` translate among logical PIO, hardware address, and CPU MMIO address.
- `BUILD_LOGIC_IO` generates `logic_in*`, `logic_out*`, `logic_ins*`, and `logic_outs*` functions for byte/word/long accesses when indirect PIO is enabled.

## Control Flow
- Registration validates fwnode, size, flags, and indirect ops, then scans existing ranges under a mutex for duplicates, overlap, and available logical address space.
- CPU-MMIO ranges occupy the low logical PIO window while indirect ranges are allocated above `MMIO_UPPER_LIMIT`.
- Lookup paths use RCU list traversal for read-side translation and emit diagnostics when no range matches.
- Generated I/O functions dispatch to native `_in*`/`_out*` or `reads*`/`writes*` for low MMIO tokens and to host `ops` callbacks for indirect ranges.

## Dependencies
- Includes OF, I/O, logic_pio, mm, RCU list, sizes, and slab headers.
- Depends on `struct logic_pio_hwaddr`, `LOGIC_PIO_CPU_MMIO`, `LOGIC_PIO_INDIRECT`, `MMIO_UPPER_LIMIT`, and `IO_SPACE_LIMIT` definitions from `linux/logic_pio.h`.

## Integration Points
- Used by host bridge and PCI/platform code that need a unified logical I/O port namespace.
- Exports logical in/out helpers for consumers when `CONFIG_INDIRECT_PIO` and `PCI_IOBASE` are configured.

## Risks
- Range overlap and size checks are critical; wrong logical windows can route port I/O to the wrong host.
- RCU protects list traversal, so unregister must keep `synchronize_rcu()` and callers must manage object lifetime.
- Indirect ops must be complete and correct for byte width and string I/O counts.
- Duplicate fwnode registration returns `-EEXIST`, which callers may treat as success per comment.

## Test/Build Signals
- Build signal: code compiles with the relevant indirect PIO configuration and exports generated helpers.
- Runtime signal: registered ranges translate correctly, invalid tokens log errors, and indirect I/O callbacks receive expected address/width/count arguments.
