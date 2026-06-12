# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_rtsym.c

## Purpose
This file reads firmware runtime symbol tables and provides lookup, read/write, scalar, and mapping helpers for symbols exposed by loaded firmware.

## Important APIs/Data Structures
Private types are `struct nfp_rtsym_entry` and `struct nfp_rtsym_table`. Public APIs include `nfp_rtsym_table_read()`, `__nfp_rtsym_table_read()`, `nfp_rtsym_count()`, `nfp_rtsym_get()`, `nfp_rtsym_lookup()`, `nfp_rtsym_size()`, typed read/write helpers, `nfp_rtsym_read_le()`, `nfp_rtsym_write_le()`, and `nfp_rtsym_map()`.

## Control Flow
The table reader opens the MIP, obtains symbol and string table addresses, reads raw entries from EMEM, reads the string table, and converts firmware entries into software `struct nfp_rtsym` descriptors. Access helpers validate type/size/bounds, translate symbol target/domain into CPP ID/address, then call CPP read/write or mapping APIs.

## Dependencies
It depends on MIP access, CPP bulk/scalar/mapping APIs, MU locality conversion, endian helpers, and NFP target constants. It also uses non-atomic IO include support for mapped 64-bit access consumers.

## Integration Points
NIC DCB maps `net.dcbcfg_tbl` through this path. Other firmware ABI users rely on runtime symbols to find shared memory tables or control registers published by firmware.

## Risks
Firmware-provided symbol and string table sizes/offsets must be valid. Unsupported target encodings, non-object direct accesses, and out-of-bounds reads/writes return errors. ABS symbols are special-cased for reads but cannot be treated like mappable memory.

## Test/Build Signals
Runtime signals include missing symbol `-ENOENT`, too-small mapping errors, unsupported scalar-size logs, out-of-bounds logs, and successful mappings through `nfp_rtsym_map()`.
