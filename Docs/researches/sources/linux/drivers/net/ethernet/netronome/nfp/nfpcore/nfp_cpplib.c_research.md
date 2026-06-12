# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpplib.c

## Purpose
This file provides convenience library helpers on top of the generic CPP read/write APIs. It implements little-endian 32/64-bit accessors, model autodetection, explicit read/write transfers, and an area mapping helper.

## Important APIs/Data Structures
Important APIs are `nfp_cpp_readl()`, `nfp_cpp_writel()`, `nfp_cpp_readq()`, `nfp_cpp_writeq()`, `nfp_cpp_model_autodetect()`, `nfp_cpp_explicit_read()`, `nfp_cpp_explicit_write()`, and `nfp_cpp_map_area()`. `nfp_bytemask()` calculates explicit transaction byte masks for 1/2/4/8-byte widths.

## Control Flow
Scalar accessors call `nfp_cpp_read/write()` and convert unaligned little-endian buffers. Explicit reads and writes acquire an explicit handle, translate `NFP_CPP_ACTION_RW` to a concrete read or write action, program target and posted completion fields, process transfers in chunks up to 128 bytes, then release the handle.

## Dependencies
It depends on `nfp_cppcore.c` APIs, unaligned endian helpers, bitfield helpers, and NFP XPB register definitions. Model autodetection reads PL device ID registers through XPB access.

## Integration Points
This file is used wherever callers need scalar CPP reads/writes or explicit access fallback. `nfp6000_pcie.c` calls explicit helpers for unaligned BAR accesses, while higher-level modules use scalar accessors for resource and NSP registers.

## Risks
Explicit transfer chunking and byte masks must match hardware semantics. Returning partial lengths versus errno must be handled by callers. Model autodetection is intentionally model-specific and should not be bypassed by generic XPB assumptions.

## Test/Build Signals
Runtime signals include successful model detection and successful scalar access to resource/NSP registers. Explicit access bugs surface as unaligned CPP access failures or incorrect data for lengths not naturally handled by BAR mappings.
