# Research: sources/linux/drivers/net/ethernet/sfc/ef100_regs.h

## Purpose
`ef100_regs.h` defines EF100/Riverhead MMIO registers, descriptor layouts, event fields, PCI capability table fields, design-parameter IDs/defaults, and enumerated hardware constants. It is the hardware layout contract used by EF100 PCI probing, NIC probing, RX/TX/event handling, and capability/design-parameter validation.

## Important APIs and Data Structures
- MMIO registers include hardware revision, NIC magic, MC soft status, MC doorbells, event-queue interrupt prime, RX/TX doorbells, time registers, and design-parameter TLV registers.
- Event definitions cover base event type, RX packet events, TX completion/timestamp events, flush/control events, driver events, and embedded/proxy events.
- Descriptor definitions cover RX descriptors and several TX descriptor formats: standard send, segment, override, TSO, mem2mem, descriptor-to-completion, and descriptor type fields.
- PCI VSEC/config-bar definitions describe Xilinx vendor capability fields, config-bar table entries, EF100 function-control-window location fields, continuation entries, invalid/expansion-ROM BAR values, and entry IDs.
- Design-parameter IDs and defaults define TSO limits, queue size granularity, compatibility flags, NMMU/EVQ parameters, and host-interface constants such as `ESE_GZ_FCW_LEN` and `ESE_GZ_RX_PKT_PREFIX_LEN`.

## Control Flow
The header has no executable logic, but its constants drive several control paths. `ef100.c` uses PCI VSEC and config-bar table bitfields to find the function control window. `ef100_nic.c` uses MC status/doorbell registers for MCDI, event type fields for dispatch, EVQ prime fields for acknowledgement, design-parameter IDs/defaults for compatibility checks, and RX prefix constants for NIC type metadata. EF100 TX/RX code uses descriptor and doorbell fields to program DMA queues.

## Dependencies
This header is standalone apart from conventional include order for bitfield macros used by implementation files. It is tightly coupled to generated or hardware-specified EF100 register naming conventions (`ER_`, `ERF_`, `ESF_`, `ESE_`) consumed by SFC register accessor macros.

## Integration Points
`ef100.c`, `ef100_netdev.c`, and `ef100_nic.c` include this file directly. The exported NIC type tables in `ef100_nic.c` expose RX prefix size/hash/timestamp offsets derived from these definitions. PCI probe correctness depends on the VSEC definitions here matching hardware/firmware. Event and descriptor handlers in EF100 RX/TX code depend on these bit positions and enumerators.

## Risks
- Any incorrect bit offset, width, struct size, or enumerator can cause invalid MMIO accesses, bad descriptor programming, incorrect event dispatch, or failed PCI capability parsing.
- Multiple fields share names or concepts across 64-bit, 128-bit, 176-bit, and 256-bit structures; using a field with the wrong structure format can compile but behave incorrectly.
- Design-parameter defaults are used as fallback compatibility values; stale defaults can overstate hardware capability.
- Constants encode Riverhead-specific revision ranges; future hardware revisions may require separate definitions rather than reusing `GZ` values.

## Test and Build Signals
Build signals include successful compilation of all EF100 files using these names and field widths. Runtime signals include successful EF100 PCI capability parsing, valid MCDI doorbell operation, event queue dispatch by expected event type values, correct RX prefix parsing, correct TX descriptor generation, and design-parameter validation accepting known hardware while rejecting incompatible parameters.
