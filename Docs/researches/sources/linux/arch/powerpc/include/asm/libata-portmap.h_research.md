# Research: sources/linux/arch/powerpc/include/asm/libata-portmap.h

## Purpose
Provides PowerPC-specific legacy IDE IRQ mapping hooks for libata. It is a thin compatibility header that maps libata’s primary and secondary legacy channels onto the platform’s PCI legacy-IDE query hook.

## Important APIs/Data Structures
The public API is just the macros `ATA_PRIMARY_IRQ(dev)` and `ATA_SECONDARY_IRQ(dev)`, both forwarding to `pci_get_legacy_ide_irq(dev, channel)`.

## Control Flow
There is no runtime logic inside the header beyond macro expansion. Callers in libata invoke the macros during port setup, and the actual control flow continues into platform-specific PCI legacy-IDE interrupt mapping code.

## Dependencies
Dependencies are implicit: a visible `pci_get_legacy_ide_irq()` declaration from the platform layer and the presence of a `struct pci_dev *dev` in caller context.

## Integration Points
The integration point is the bridge between generic ATA probing and the PowerPC machine description’s PCI interrupt routing logic, usually via `ppc_md.pci_get_legacy_ide_irq` behind the generic wrapper.

## Risks
Risk is low but platform-sensitive. If a platform does not implement legacy IDE IRQ mapping correctly, libata will get the wrong interrupt number while this header still appears trivially correct.

## Test/Build Signals
Build signals are simple include coverage in libata paths. Runtime validation should include legacy IDE devices on PowerPC platforms that still rely on PCI legacy IRQ routing.
