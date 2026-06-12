# Research: sources/linux/arch/xtensa/lib/pci-auto.c

**Purpose**
Implements a simple PCI auto-configuration scan for Xtensa host bridges, assigning BARs, bridge windows, and interrupt lines while walking subordinate buses.

**Important APIs/Data Structures**
- Helpers `pciauto_setup_bars()`, `pciauto_setup_irq()`, `pciauto_prescan_setup_bridge()`, and `pciauto_postscan_setup_bridge()`.
- Public scanner `pciauto_bus_scan(struct pci_controller *, int)`.

**Control Flow**
The scanner seeds global IO/memory allocation cursors from the host bridge, iterates devfns on the current bus, identifies device/header types, assigns BAR space by sizing each BAR with all-ones writes, configures interrupt lines through the host bridge callback, and recursively scans subordinate buses around bridge window pre/post setup. It also tracks multifunction probing state and enables command bits after resources are assigned.

**Dependencies**
- Linux PCI core types/config-space helpers and Xtensa `pci_controller` bridge abstraction.

**Integration Points**
- Used by Xtensa PCI-capable platform code when firmware does not fully enumerate buses.
- Consumers must provide config ops, resource windows, and optional IRQ mapping callbacks.

**Risks**
- Uses global allocation cursors and static scratch `pci_dev`/`pci_bus` objects, so it is simple but not reentrant or concurrency-friendly.
- Resource sizing and bridge-window allocation are coarse and assume conventional PCI layouts.
- IRQ pin normalization can mask broken firmware descriptions rather than expose them early.

**Test/Build Signals**
- Build signal: only linked when `CONFIG_PCI` selects `pci-auto.o` from the Xtensa lib Makefile.
- Runtime signal: debug output describes BAR sizes, IRQ assignment, and bridge window choices during enumeration.
