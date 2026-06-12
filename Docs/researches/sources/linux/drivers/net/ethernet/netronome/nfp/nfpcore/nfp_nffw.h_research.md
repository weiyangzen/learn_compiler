# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.h

## Purpose
This header declares APIs for firmware metadata: NFFW info, MIP access, and runtime symbols. It is the shared interface for firmware table consumers in nfpcore and app code.

## Important APIs/Data Structures
It declares opaque `struct nfp_nffw_info`, `struct nfp_mip`, and `struct nfp_rtsym_table`. It defines `enum nfp_rtsym_type`, `struct nfp_rtsym`, special RTSYM targets, and APIs for NFFW open/close, MIP accessors, RTSYM table reading, lookup, read/write, scalar access, and mapping.

## Control Flow
The typical sequence is open/read MIP metadata, build an RTSYM table from symbol/string tables, look up symbols by name, then read/write or map the target memory. NFFW state is explicitly closed by callers; RTSYM table ownership is allocated by the implementation.

## Dependencies
It relies on Linux integer types through included context and on `struct nfp_cpp` declarations from consuming files. Implementations live in `nfp_nffw.c`, `nfp_mip.c`, and `nfp_rtsym.c`.

## Integration Points
NIC DCB maps `net.dcbcfg_tbl` through the RTSYM path. Other app and PF code can use these declarations to find firmware ABI symbols and map shared memory regions.

## Risks
The header exposes direct firmware symbol access, so callers must check symbol type, size, and error pointers carefully. Mis-sized writes or wrong symbol names can affect firmware-visible memory.

## Test/Build Signals
Compile signals include successful linkage of RTSYM and MIP helpers. Runtime signals include successful symbol lookup/mapping and absence of out-of-bounds RTSYM errors.
