# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-cpd.h

## Purpose
This header defines IPU6 CPD firmware container layouts and declares validation/package-directory APIs. It documents the host-side view of CPD headers, entries, metadata extensions, metadata components, and client package headers.

## Important APIs/data structures
Important constants define system/version/name lengths, metadata extension/image types, package-directory indices, client package type, and hash sizes for IPU6 and IPU6SE. Structures include `ipu6_cpd_module_data_hdr`, `ipu6_cpd_hdr`, `ipu6_cpd_ent`, `ipu6_cpd_metadata_cmpnt_hdr`, `ipu6_cpd_metadata_cmpnt`, `ipu6se_cpd_metadata_cmpnt`, `ipu6_cpd_metadata_extn`, and `ipu6_cpd_client_pkg_hdr`. Public APIs are `ipu6_cpd_create_pkg_dir()`, `ipu6_cpd_free_pkg_dir()`, and `ipu6_cpd_validate_cpd_file()`.

## Control flow
This header has no executable flow. The implementation reads these packed layouts directly from firmware bytes, so layout declarations drive parsing and validation order in `ipu6-cpd.c`.

## Dependencies
It forward-declares `struct ipu6_device` and `struct ipu6_bus_device`. The packed structures rely on Linux integer typedefs being available through including translation units.

## Integration points
The header is included by CPD parsing code and firmware load/authentication paths. The metadata component definitions must align with `isp->cpd_metadata_cmpnt_size`, and package-directory constants are later interpreted by firmware/CSE.

## Risks
Packed firmware ABI structures are fragile: changing field order, size, or packing breaks parsing. IPU6 and IPU6SE use different hash sizes, so callers must use the correct component size. The header exposes no inline validation; all safety depends on the implementation checking sizes before dereferencing firmware bytes.

## Test/build signals
Build signals include successful compilation of `ipu6-cpd.c`. Runtime signals include CPD validation against representative IPU6/IPU6SE firmware and successful package-directory creation consumed by authentication.
