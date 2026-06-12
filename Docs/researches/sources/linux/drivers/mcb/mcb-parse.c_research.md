# Research: sources/linux/drivers/mcb/mcb-parse.c

## Purpose
This file parses MEN Chameleon FPGA descriptor tables and turns general device descriptors into `mcb_device` instances with memory and IRQ resources.

## Important APIs/Data Structures
The primary exported API is `chameleon_parse_cells(struct mcb_bus *bus, phys_addr_t mapbase, void __iomem *base)`. It uses `struct chameleon_fpga_header`, `struct chameleon_gdd`, `struct chameleon_bdd`, and `struct chameleon_bar` from `mcb-internal.h`. `for_each_chameleon_cell()` iterates descriptors by reading the high descriptor-type nibble.

## Control Flow
The parser copies the FPGA header, validates `CHAMELEONV2_MAGIC`, fills bus revision/model/minor/name, discovers BAR information, then iterates descriptors until `CHAMELEON_DTYPE_END`. General descriptors allocate an MCB device, decode ID/revision/variant/BAR/group/instance, validate the BAR, compute memory start/end from BAR plus offset/size, set IRQ, and register the device. Bridge descriptors currently call a stub and advance.

## Dependencies
The file depends on MMIO reads, allocation helpers, resource constants, the MCB core allocation/registration API, and the private Chameleon descriptor header.

## Integration Points
Both PCI and LPC carriers call this parser after mapping a Chameleon table. The returned positive value is the parsed table size, used by carriers to shrink the requested mapping/resource size.

## Risks
Only Chameleon v2 is supported. IO-mapped devices are skipped, not registered. Bridge descriptor parsing is a stub, so nested/bridged Chameleon devices are not instantiated. Invalid descriptor types abort parsing and unwind the temporary BAR/header allocations.

## Test/Build Signals
Expected runtime signals are debug output with the number of parsed cells and table size, plus MCB devices named from decoded IDs. Test inputs should include missing BARs, unassigned BARs, IO BARs, zero cells, invalid magic, and invalid descriptor types.
