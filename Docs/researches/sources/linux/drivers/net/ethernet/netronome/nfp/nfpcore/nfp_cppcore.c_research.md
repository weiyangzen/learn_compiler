# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cppcore.c

## Purpose
This file implements the generic NFP CPP object model. It manages CPP handles, area lifetime/refcounts, area caches, resource bookkeeping, direct read/write helpers, XPB helpers, and explicit transaction wrappers.

## Important APIs/Data Structures
Major private structures are `struct nfp_cpp`, `struct nfp_cpp_resource`, `struct nfp_cpp_area`, `struct nfp_cpp_area_cache`, and `struct nfp_cpp_explicit`. Public APIs include `nfp_cpp_from_operations()`, `nfp_cpp_free()`, `nfp_cpp_area_alloc*()`, `nfp_cpp_area_acquire/release()`, `nfp_cpp_read/write()`, `nfp_xpb_readl/writel/writelm()`, and `nfp_cpp_explicit_*()`.

## Control Flow
`nfp_cpp_from_operations()` allocates a CPP device, calls low-level init, autodetects model, reads the IMB table, calculates MU locality, and registers the child device. Direct reads/writes try an LRU area cache first, otherwise allocate/acquire a temporary area. Explicit calls allocate a handle, populate command fields, execute through low-level callbacks, and release the handle.

## Dependencies
The core delegates hardware-specific behavior through `struct nfp_cpp_operations`, supplied by `nfp6000_pcie.c` here. It depends on `nfp_cpplib.c` for model autodetect and explicit helpers, `nfp_target.c` for island translation, and ARM register definitions from `nfp_arm.h`.

## Integration Points
Almost every nfpcore component integrates through this file. Resource tables, HWInfo, MIP/RTSYM, NSP commands, and NIC DCB all use CPP reads, mapped areas, or explicit transactions provided here.

## Risks
Lifetime management is subtle: area `kref`, acquire `refcount`, hardware resource list entries, and area cache ownership must stay coherent. Partial read/write return handling, wait queue wakeups, and IMB translation failures are critical error paths.

## Test/Build Signals
Build signals include references to all CPP API symbols. Runtime signals include successful `Model: ... SN: ... Ifc: ...` logging, valid IMB table reads, and absence of dangling-area warnings during `nfp_cpp_free()`.
