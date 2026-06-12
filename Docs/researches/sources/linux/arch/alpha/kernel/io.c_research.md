# Research: sources/linux/arch/alpha/kernel/io.c

## Purpose
This file provides the out-of-line Alpha implementations of port I/O, MMIO accessors, repeated I/O transfer helpers, I/O-memory memcpy/set helpers, VGA word-copy helpers, and generic `ioport_map` shims. It is the architecture-side implementation behind the standard Linux `inb/outb/readl/writel/...` API surface.

## Important APIs/Data Structures
- Ordered accessor families: `ioread{8,16,32,64}()`, `iowrite{8,16,32,64}()`, `read{b,w,l,q}()`, `write{b,w,l,q}()`, and `_relaxed` variants.
- Raw accessors: `__raw_read*()` / `__raw_write*()`.
- Legacy port helpers: `inb/inw/inl` and `outb/outw/outl`.
- Repetition helpers: `ioread*_rep`, `iowrite*_rep`, `ins*`, `outs*`.
- I/O memory helpers: `memcpy_fromio()`, `memcpy_toio()`, `_memset_c_io()`, `scr_memcpyw()`, `scr_memmovew()`.
- `ioport_map()` / `ioport_unmap()`: generic port-token helpers.

## Control Flow
Most high-level accessors enforce Alpha ordering by wrapping platform-specific primitives from `asm/io.h` with `mb()` barriers. Port I/O is implemented by mapping the port with `ioport_map()` and then calling the matching MMIO accessor. Repetition helpers optimize alignment cases by combining small accesses into word-sized stores/loads where possible, but still fall back to byte/packed copies when buffers are unaligned. The memcpy/set helpers progressively widen transfers from byte to halfword/word/quadword when alignment allows, then finish any tail bytes and issue a final barrier. VGA helpers detect whether source and/or destination are I/O addresses and choose memory, MMIO copy, or mixed copy behavior accordingly.

## Dependencies
- Platform-specific low-level I/O macros and token classifiers from `<asm/io.h>`.
- Optional VGA helpers from `<asm/vga.h>`.
- Standard kernel utility headers for types and `memcpy`.
- Machine-vector-selected primitives through `IO_CONCAT(__IO_PREFIX, ...)`.

## Integration Points
- Exported symbols make these accessors available to the wider kernel and loadable modules on Alpha.
- Port and MMIO users across the architecture, including `pc873xx.c`, `es1888.c`, IRQ controllers, and PCI sysfs legacy access, depend on this file.
- `ioport_map()` bridges generic callers to machine-vector-specific address encoding.

## Risks
- Ordering semantics are architecture-specific; removing or misplacing barriers can create hard-to-debug device ordering bugs.
- Some repeated-transfer functions document that fully inlined simple versions break real hardware, so apparently redundant loops are deliberate.
- `ioport_unmap()` is a no-op, which is correct for Alpha tokens but can surprise generic code reviewers.
- Alignment-sensitive widening logic is performance-driven and easy to break with subtle pointer arithmetic mistakes.

## Test/Build Signals
- Build signals: exports a large set of architecture I/O symbols and requires the selected low-level platform I/O primitives to exist.
- Runtime signals: broad system impact, including working console/PCI/IDE/super-IO access, correct legacy port reads/writes, and functioning sysfs legacy PCI access.
- No dedicated tests exist; regressions show up as pervasive device I/O failures.
