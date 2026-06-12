# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mip.c

## Purpose
This file locates and reads the firmware MIP structure from device memory. The MIP provides firmware identity and runtime symbol/string table locations.

## Important APIs/Data Structures
The private `struct nfp_mip` mirrors the firmware MIP header, including signature, version, symbol table address/size, string table address/size, and firmware name. Public APIs are `nfp_mip_open()`, `nfp_mip_close()`, `nfp_mip_name()`, `nfp_mip_symtab()`, and `nfp_mip_strtab()`.

## Control Flow
`nfp_mip_open()` allocates a local copy, calls `nfp_mip_read_resource()`, which opens the NFFW table, retrieves the first loaded firmware MIP CPP ID and address, reads it, and validates signature/version. Accessor functions expose selected decoded fields.

## Dependencies
It depends on `nfp_nffw.c` to find the MIP location and on CPP reads to copy the structure from device memory. It uses little-endian conversion for table offsets and sizes.

## Integration Points
`nfp_rtsym.c` consumes MIP symbol and string table locations to build the runtime symbol cache. Firmware-loading diagnostics and app setup may also use the firmware name.

## Risks
If the NFFW table is absent, uninitialized, or points to invalid firmware data, MIP open returns NULL. The MIP name is forcibly terminated locally, but other fields still rely on firmware-provided size/address values being sane for later consumers.

## Test/Build Signals
Runtime signals include warnings for incorrect MIP signature or unsupported MIP version and errors for failed MIP reads. Successful RTSYM table reading is an indirect positive signal.
