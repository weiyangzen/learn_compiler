# Research: sources/linux/drivers/firewire/ohci.h

## Purpose
This header defines the OHCI 1394 register map, interrupt/event constants, DMA context register offsets, and inline serializer/deserializer helpers for OHCI-specific asynchronous transmit, isochronous transmit, and self-ID data formats. It is shared by the early DMA initialization path, the main OHCI driver, and KUnit tests.

## Important APIs/Data Structures
The register constants cover global OHCI registers such as `OHCI1394_Version`, `OHCI1394_HCControlSet/Clear`, `OHCI1394_IntEvent/Mask`, `OHCI1394_LinkControlSet/Clear`, `OHCI1394_NodeID`, `OHCI1394_PhyControl`, request filters, async context bases, and ISO context bases. Interrupt and event constants include async completion, receive packet, isochronous, self-ID, bus reset, posted write, cycle, and error bits. Inline helper families include `ohci1394_at_data_get/set_*()`, `ohci1394_it_data_get/set_*()`, `ohci1394_self_id_count_*()`, and `ohci1394_self_id_receive_q0_*()`.

## Control Flow
This file has no independent runtime loop. Its inline functions perform read-modify-write operations on quadlet arrays or bitfield extraction from register values. The setters clear a field mask and OR in a shifted value; getters apply mask and shift operations, with little-endian conversion for OHCI DMA data stored as `__le32`.

## Dependencies
The file expects Linux fixed-width integer, boolean, endian, and bit operation types/macros from the including translation units. It is included by `ohci.c`, `init_ohci1394_dma.c`, and `ohci-serdes-test.c`.

## Integration Points
`ohci.c` uses the register offsets for MMIO programming and the helper functions when constructing AT/IT DMA data and decoding self-ID DMA metadata. `init_ohci1394_dma.c` reuses the register definitions for early-boot programming. `ohci-serdes-test.c` validates the helper functions against representative quadlet literals.

## Risks
Register constants directly encode the OHCI hardware ABI; mistakes are controller-breaking. Several setters accept unbounded integer arguments and rely on masks to truncate oversized values rather than validating caller intent. The inline functions assume the caller supplies arrays with enough quadlets for the accessed fields. Header comments note format differences between bus packet headers and OHCI AT/IT DMA data, so using the wrong helper family would serialize incompatible data.

## Test/Build Signals
Build signals are successful inclusion in the main OHCI driver, early DMA file, and KUnit test. Runtime validation comes indirectly from working OHCI controller initialization and packet transmission. Direct serializer coverage is in the `firewire-ohci-serdes` KUnit suite.
