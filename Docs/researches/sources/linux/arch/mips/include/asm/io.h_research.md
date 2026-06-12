# Research: sources/linux/arch/mips/include/asm/io.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It sits in performance-sensitive low-level paths where the header content directly shapes generated code.

## Important APIs/Data Structures
Key structs include `struct pci_dev`. Inline helpers include `set_io_port_base()`, `__virt_to_phys_nodebug()`, `virt_to_phys()`, `isa_virt_to_bus()`, `isa_bus_to_virt()`. The macro surface is anchored by `_ioswabb`, `_ioswabw`, `_ioswabl`, `_ioswabq`, `iobarrier_rw`, `iobarrier_r`, `iobarrier_w`, `iobarrier_sync`, `virt_to_phys`, `ioremap`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `set_io_port_base()`, `__virt_to_phys_nodebug()`, `virt_to_phys()`, `isa_virt_to_bus()`, `isa_bus_to_virt()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/compiler.h`, `linux/types.h`, `linux/irqflags.h`, `asm/addrspace.h`, `asm/barrier.h`, `asm/bug.h`, `asm/byteorder.h`, `asm/cpu.h`, `asm/cpu-features.h`, `asm/page.h`. Compile-time variation is controlled by `CONFIG_DEBUG_VIRTUAL`, `CONFIG_CPU_CAVIUM_OCTEON`, `CONFIG_64BIT`, `CONFIG_DMA_NONCOHERENT`, `CONFIG_PCI`, `CONFIG_PCI_DRIVERS_LEGACY`.

## Integration Points
Driver MMIO, port I/O, DMA cache maintenance, and PCI mapping code include this header directly.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 564 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
