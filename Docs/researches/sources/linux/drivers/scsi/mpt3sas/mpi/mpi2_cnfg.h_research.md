# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_cnfg.h

## Purpose
`mpi2_cnfg.h` is the MPI v2.x configuration contract for the mpt3sas driver family. It defines the request/reply messages used to fetch or update IOC configuration pages, the common normal and extended page headers, page-address encodings, page type IDs, page versions, and the packed data layouts for manufacturing, IO unit, IOC, BIOS, RAID, SAS, enclosure, log, driver-mapping, Ethernet, and MPI 2.6 PCIe/NVMe configuration pages.

The file is declarative rather than executable: it gives host code exact C layouts and bit definitions for data exchanged with controller firmware.

## Important APIs/Data Structures
- `MPI2_CONFIG_PAGE_HEADER`, `MPI2_CONFIG_PAGE_HEADER_UNION`, `MPI2_CONFIG_EXTENDED_PAGE_HEADER`, and `MPI2_CONFIG_EXT_PAGE_HEADER_UNION` are the generic page descriptors. Normal pages use a byte `PageLength`; extended pages use `ExtPageLength` and `ExtPageType`.
- `MPI2_CONFIG_REQUEST` and `MPI2_CONFIG_REPLY` are the configuration message API. The request combines `Action`, optional `ExtPageLength`/`ExtPageType`, `Header`, `PageAddress`, and `PageBufferSGE`; the reply returns status plus the resolved header.
- `MPI2_CONFIG_ACTION_*` values describe the operation: read header, read/write current page, read/write NVRAM/defaults, and get changeable masks.
- `MPI2_CONFIG_PAGETYPE_*`, `MPI2_CONFIG_PAGEATTR_*`, and `MPI2_CONFIG_EXTPAGETYPE_*` classify pages and encode whether they are read-only, changeable, or persistent.
- Page-address macros such as `MPI2_SAS_DEVICE_PGAD_*`, `MPI2_PHYSDISK_PGAD_*`, `MPI2_RAID_PGAD_*`, `MPI26_PCIE_DEVICE_PGAD_*`, and `MPI26_PCIE_LINK_PGAD_*` define the bit packing for selecting a specific page instance or walking to the next handle.
- Manufacturing pages include board identity, hardware settings, connector information, product-specific pages, vendor/device IDs, and IR policy controls.
- IO Unit and IOC pages expose adapter identity, NVDATA versions, cache/NCQ/IR policy, GPIOs, RAID accelerator capability, thermal sensors, credit allocation, persistent spin-up controls, facts-like capability flags, and event masks.
- BIOS pages define boot options and boot-device representations, including SAS WWID, enclosure/slot, device name, adapter order, and auxiliary adapter order data.
- RAID volume, physical disk, and RAID configuration pages define volume settings/status, supported disk capabilities, physical disk state, inquiry data, path lists, and topology membership.
- SAS extended pages define IO unit PHY state/configuration, expander data, SAS device identity and flags, SAS PHY event counters/configuration, SAS port membership, and enclosure metadata.
- MPI 2.6 PCIe pages define PCIe IO unit, switch, device, link status, link event counters, NVMe/device access status, link rates, retimer flags, and SGL/capability metadata.

## Control Flow
There is no local runtime control flow, but the wire protocol implied by the declarations is:

1. Build an `MPI2_CONFIG_REQUEST` with a config `Action`, target `Header`, and `PageAddress`.
2. For header discovery, request `MPI2_CONFIG_ACTION_PAGE_HEADER` and use the returned `MPI2_CONFIG_REPLY` header fields to size the buffer.
3. For reads or writes, provide a `PageBufferSGE` that points at the page buffer and use one of the read/write action codes.
4. Interpret the returned buffer using the page type, extended page type, page number, and page version macros from this file.
5. For array-backed pages, use runtime count fields such as `NumPhys`, `NumSensors`, `NumElements`, `NumLinkEvents`, `NumLogEntries`, or `Header.PageLength` before indexing flexible arrays.
6. To enumerate topology objects, use `*_PGAD_FORM_GET_NEXT_*` page-address forms and then switch to handle, physical disk number, port number, or link number forms for direct access.

## Dependencies
- Uses fixed-width MPI scalar aliases such as `U8`, `U16`, `U32`, and `U64`.
- Uses `MPI2_VERSION_UNION` for firmware/NVDATA/page version fields.
- Uses `MPI2_SGE_IO_UNION` in `MPI2_CONFIG_REQUEST` for page-buffer DMA descriptors.
- Uses MPI constants defined outside this file for some fields, including SGL flags, LUN encoding, SAS negotiated link-rate values, and SAS device-info values.
- The structures depend on firmware-compatible field order and byte offsets. Many comments document exact offsets, so ABI layout stability is the main dependency.

## Integration Points
- The mpt3sas configuration path uses these definitions when reading controller facts, topology, device, enclosure, RAID, BIOS, and persistent mapping pages.
- Discovery and topology code consumes SAS IO unit, expander, SAS device, SAS PHY, SAS port, and enclosure pages.
- RAID and IR support consumes manufacturing page 4, IOC page 6, RAID volume pages, RAID physical disk pages, and RAID configuration page 0.
- Firmware/NVDATA utilities and management paths use page action codes and NVRAM/default/current-page variants.
- PCIe/NVMe support consumes the MPI 2.6 PCIe IO unit, switch, device, and link page families.

## Risks
- These are firmware wire layouts; changing field order, type width, offset, or page-version constants can break controller communication.
- Several structures have flexible arrays or bounded arrays with explicit comments requiring runtime count validation. Treating compile-time maximums as real counts can overrun buffers or ignore firmware-provided sizes.
- Page-address macros pack multiple meanings into one `U32`; using the wrong form mask or shift can address the wrong target object.
- MPI version prefixes matter. Names with `MPI25` or `MPI26` are not generally valid for older MPI 2.0 controllers.
- Many flags are bit masks over persistent controller behavior. Misinterpreting read-only/changeable/persistent attributes can write unsupported or destructive configuration.
- The file references constants in sibling MPI headers; including it without its expected type and SGE definitions will not compile.

## Test/Build Signals
- Header-level signal: compiling a translation unit that includes the expected MPI base headers and this file should succeed without redefining MPI scalar, SGE, or version types.
- ABI signal: consumers should continue to match documented offsets for request/reply headers and major page structures.
- Runtime signal: config page header reads should return plausible page lengths, page versions matching the defined `*_PAGEVERSION` constants, and successful IOC status before page data is decoded.
- Topology signal: enumeration using `GET_NEXT` page-address forms should terminate cleanly and count fields should match the number of array entries consumed.
