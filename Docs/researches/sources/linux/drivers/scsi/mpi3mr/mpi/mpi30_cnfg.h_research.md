# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_cnfg.h

## Purpose
This header defines the MPI 3.0 configuration page protocol structures and constants used by the MPI3MR driver. It describes how the host requests controller configuration pages and how firmware represents manufacturing, IO unit, IOC, driver, security, SAS, PCIe, enclosure, and device configuration data on the wire.

## Important APIs/data structures
`struct mpi3_config_request` is the main configuration request message. It carries host tag, function, change count, target page version/number/type, action, page address, page length, proxy IOC number, message flags, and an SGL union for data transfer. `struct mpi3_config_page_header` is the shared prefix for most page structures and records page version, number, attribute, length, and type.

The header defines page type constants (`MPI3_CONFIG_PAGETYPE_*`), page attributes, read/write actions, and page-address forms for device, SAS expander, SAS phy, SAS port, enclosure, PCIe switch, PCIe link, security, and instance addressing. It also defines common SAS link-rate, phy-info, programmed/hardware rate, slot, temperature-sensor, and Broadcom device-ID constants.

The bulk of the file is a set of packed-by-layout C structures for configuration page families: manufacturing pages `mpi3_man_page*`, IO unit pages `mpi3_io_unit_page*`, IOC pages, driver pages, security pages, SAS IO unit/expander/port/phy pages, PCIe IO unit/switch/link pages, enclosure page 0, and device pages 0/1. Many variable-length arrays are represented with configurable `*_MAX` defaults of `1`, such as PHY lists, resource entries, allowed commands, trigger elements, trusted roots, and topology elements.

## Control flow
There is no executable control flow. The intended flow is protocol-driven: driver code fills `mpi3_config_request` with an action such as page-header read, current/default/persistent read, or current/persistent write; firmware returns or consumes a buffer whose first bytes match `mpi3_config_page_header`; the driver then interprets the buffer as the page structure matching `page_type`, `page_number`, and page address.

The page-address macros guide enumeration flows. For example, "get next handle" forms support walking devices, expanders, enclosures, PCIe switches, ports, links, and security slots, while handle or phy-number forms address a specific object. Page version macros let callers validate structure compatibility before relying on fields.

## Dependencies
The header depends on Linux endian typedefs such as `__le16`, `__le32`, `__le64`, and `u8`. It also depends on MPI common definitions from surrounding includes, especially `union mpi3_sge_union` for config request data buffers and other MPI version or SGL unions used by page structures. It is declarative and assumes the including MPI3MR code handles DMA mapping, message submission, and endian conversion.

## Integration points
MPI3MR firmware-management code uses these definitions to query controller identity, board manufacturing data, GPIO/ISTWI resources, IO unit capabilities, firmware configuration, allowed commands, security roots/certificates/diagnostic features, SAS topology, PCIe topology, enclosure metadata, and exposed device properties. The structures are integration contracts with firmware and often map directly to buffers transferred through the controller's request/reply queues.

This header also integrates indirectly with transport and SCSI device exposure: SAS and PCIe topology pages inform transport attributes, enclosure pages support enclosure mapping, and device pages describe SAS/SATA, PCIe/NVMe, and virtual-drive forms that higher-level driver code can translate into kernel devices and queue limits.

## Risks
The structures are wire ABI. Field order, size, array default macros, endian annotations, and page version constants must match firmware exactly. Variable-length arrays represented as default size one require callers to allocate buffers based on page length or firmware-reported counts rather than `sizeof(struct ...)` alone. Bit masks and shifts encode many overlapping fields; incorrect masking can misclassify link rates, device forms, security state, or topology addresses.

Configuration writes can affect persistent controller behavior, security state, link settings, and exposed devices, so callers need strict validation of action, page address, and page length. Because most fields are little-endian, direct arithmetic or comparisons without conversion can break on big-endian systems.

## Test/build signals
Build signals are successful compilation of MPI3MR code that includes this header with all common MPI types defined. Protocol validation should cover page-header reads for representative page types, enumeration via get-next page-address forms, endian conversion of handles and counters, page version checks, and allocation based on page length/count fields. Runtime signals include successful controller discovery, topology enumeration, SAS/PCIe transport attribute population, security-page reads, and device page interpretation without IOC status or size errors.
