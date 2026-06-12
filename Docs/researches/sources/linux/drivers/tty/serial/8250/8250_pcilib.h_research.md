# Research: sources/linux/drivers/tty/serial/8250/8250_pcilib.h

## Purpose
This header declares the shared helper interface for PCI-backed 8250 serial drivers. It keeps the helper declarations separate from their implementation in `8250_pcilib.c` so generic and vendor-specific PCI drivers can set up `uart_8250_port` resources consistently.

## Important APIs/Data Structures
- Forward declarations for `struct pci_dev` and `struct uart_8250_port` avoid forcing every includer to consume full PCI and 8250 definitions through this header.
- `serial8250_pci_setup_port()` declares the BAR-to-8250-port setup helper, including BAR number, per-port offset, register shift, and mapped MMIO base arguments.
- `serial_8250_warn_need_ioport()` declares the shared warning/error helper for I/O-port resources on builds without I/O-port support.
- The header includes `<linux/types.h>` for fixed-width types such as `u8` and pointer annotations used in the function signatures.

## Control Flow
This header has no executable control flow. Its role is compile-time interface exposure:
1. A PCI serial driver includes this header.
2. The driver calls `serial8250_pci_setup_port()` while building each `uart_8250_port`.
3. The linked implementation in `8250_pcilib.c` performs BAR validation and resource-field population.

## Dependencies
- Depends only on Linux type definitions directly.
- Semantically depends on the PCI core and 8250 core types represented by forward declarations.
- The declarations correspond to GPL namespace exports in `8250_pcilib.c`.

## Integration Points
- Included by PCI serial drivers that need shared setup logic, notably the generic PCI driver and Microchip PCI1XXXX driver in this file group.
- The `void __iomem *iomem` argument establishes the expected MMIO mapping contract between caller and helper.
- The header is the local API boundary for the `"SERIAL_8250_PCI"` helper namespace.

## Risks
- There is no include guard in the file. In practice this tiny declaration header may be included only once per translation unit, but repeated inclusion would rely on compatible repeated declarations.
- Because only forward declarations are present, callers must include the real PCI and 8250 definitions elsewhere before dereferencing those structures.
- Any signature change must be synchronized with all consumer drivers and the exported implementation.

## Test/Build Signals
- Build signal: consumers should compile cleanly when they include this header and link against `8250_pcilib.c`.
- Build failure signal: mismatched function signatures between this header and `8250_pcilib.c` would be caught by compiler diagnostics.
- Integration signal: modules using the declared symbols must import the export namespace in their module metadata.
