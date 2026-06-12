# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.c

## Purpose
This file reads the NFP firmware-info resource (`nfp.nffw`) and extracts the MIP location for the first loaded firmware image.

## Important APIs/Data Structures
Private firmware table views include `struct nffw_meinfo`, `struct nffw_fwinfo`, `struct nfp_nffw_info_v1`, `struct nfp_nffw_info_v2`, `struct nfp_nffw_info_data`, and `struct nfp_nffw_info`. Public APIs are `nfp_nffw_info_open()`, `nfp_nffw_info_close()`, and `nfp_nffw_info_mip_first()`.

## Control Flow
`nfp_nffw_info_open()` acquires the NFFW resource, reads the whole table, checks initialization and version, and returns locked state. `nfp_nffw_info_mip_first()` finds the first loaded firmware entry, extracts MIP CPP ID/address, and adjusts MU direct-access bits when firmware marks MU direct addressing.

## Dependencies
It depends on resource acquisition, CPP reads, endian helpers, NFP MU address constants, and `nfp_cpp_mu_locality_lsb()`.

## Integration Points
`nfp_mip.c` uses this file to locate the MIP. Runtime symbol table loading and app metadata discovery are downstream of this path.

## Risks
Version handling supports versions 0/1/2 only, and unsupported or uninitialized tables return failure. The code assumes the resource size can contain the maximum local table structure; firmware/table mismatch can break MIP discovery.

## Test/Build Signals
Runtime signals are mostly indirect: MIP open succeeds only when NFFW opens and yields a valid loaded firmware entry. Error return from `nfp_nffw_info_open()` indicates resource, read, size, init, or version problems.
