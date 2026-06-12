# Research: sources/linux/arch/parisc/lib/iomap.c

## Purpose
- Implements the PA-RISC `iomap` compatibility layer that backs generic `ioread*`, `iowrite*`, repeated port-I/O helpers, and `ioport_map`/`ioport_unmap`.
- Bridges two access models: direct dereference of virtually mapped MMIO addresses and indirect, region-encoded addresses used for legacy I/O port space and legacy I/O memory.

## Important APIs/Data Structures
- `struct iomap_ops` groups per-region callbacks for scalar reads/writes, endianness variants, optional 64-bit accesses, and repeated transfer helpers.
- `ioport_ops` maps accesses onto `inb/inw/inl`, `outb/outw/outl`, and `ins*/outs*` primitives for port space.
- `iomem_ops` maps accesses onto `read*`, `write*`, `__raw_read*`, and `__raw_write*` primitives for legacy MMIO pointers.
- Exported APIs are `ioread8/16/16be/32/32be[/64/64be]`, `iowrite8/16/16be/32/32be[/64/64be]`, `ioread*_rep`, `iowrite*_rep`, `ioport_map`, `ioport_unmap`, and `pci_iounmap`.
- Address classification macros `INDIRECT_ADDR`, `ADDR_TO_REGION`, `IOPORT_MAP_BASE`, and `ADDR2PORT` define the encoded-address scheme, with different bit positions on 32-bit and 64-bit kernels.

## Control Flow
- The file defines two callback tables first: one for I/O ports and one for legacy MMIO, then installs them into `iomap_ops[0]` and `iomap_ops[7]`.
- Each exported `ioread*`/`iowrite*` helper checks `INDIRECT_ADDR(addr)`. Direct addresses are read or written by plain loads/stores with explicit little-endian conversions for the non-`be` variants; indirect addresses dispatch through `iomap_ops[ADDR_TO_REGION(addr)]`.
- Repeated-transfer helpers follow the same branch pattern. Direct accesses use simple loops over the pointed location, while indirect accesses delegate to port/MMIO-specific bulk handlers.
- `ioport_map()` manufactures an encoded indirect pointer by OR-ing the port number with `IOPORT_MAP_BASE`; `ioport_unmap()` and `pci_iounmap()` only call `iounmap()` for non-indirect addresses.

## Dependencies
- Depends on Linux I/O and PCI headers: `<linux/ioport.h>`, `<linux/pci.h>`, `<linux/export.h>`, and `<asm/io.h>`.
- Relies on architecture-provided port-I/O primitives (`inb`, `outw`, `insl`, etc.), MMIO primitives (`readl`, `__raw_writel`, etc.), byte-order helpers, and `unlikely()`.
- Optional 64-bit helpers are gated by `CONFIG_64BIT`; `pci_iounmap()` is only present under `CONFIG_PCI`.

## Integration Points
- Exports the standard generic I/O accessor names expected by drivers and by common kernel subsystems.
- Encoded addresses from `ioport_map()` feed back into the same dispatch layer, so driver code can use one accessor family across port and MMIO cases.
- `pci_iounmap()` integrates with PCI resource teardown on PA-RISC while preserving the synthetic port mappings used by `ioport_map()`.

## Risks
- `iomap_ops` only initializes regions `0` and `7`; any indirect address that encodes another region would dereference a null ops pointer.
- Direct-access fast paths use raw pointer dereferences for repeated helpers and big-endian variants, so correctness depends on PA-RISC address conventions and existing mapping guarantees.
- The separation between endian-swapping and raw accesses is manual; using the wrong accessor changes device-visible byte order silently.

## Test/Build Signals
- Build signals are the exported symbol set and the `CONFIG_64BIT`/`CONFIG_PCI` conditional sections compiling cleanly.
- Runtime confirmation comes from drivers successfully using `ioread*`, `iowrite*`, and `ioport_map()` on PA-RISC hardware without misordered bytes or faults.
- Failures would surface as broken device probing, incorrect register values, or crashes when an unexpected indirect region is used.
