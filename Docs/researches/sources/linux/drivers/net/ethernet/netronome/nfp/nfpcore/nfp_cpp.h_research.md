# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpp.h

## Purpose
This header is the public low-level CPP access API for the NFP driver. It defines CPP ID packing, interface ID packing, logging helpers, area access primitives, explicit transaction APIs, resource/mutex helpers, and mapping helpers.

## Important APIs/Data Structures
Core types are opaque `struct nfp_cpp`, `struct nfp_cpp_area`, `struct nfp_cpp_explicit`, and `struct nfp_cpp_operations`. Important macros include `NFP_CPP_ID()`, `NFP_CPP_ISLAND_ID()`, `NFP_CPP_INTERFACE()`, field extractors, and `NFP_CPP_ACTION_RW`. Public APIs include `nfp_cpp_read/write`, `nfp_cpp_area_*`, `nfp_cpp_explicit_*`, `nfp_xpb_*`, `nfp_resource_*`, and `nfp_cpp_mutex_*`.

## Control Flow
The header defines API contracts rather than flow. Typical use is to create a `struct nfp_cpp`, allocate or map an area, acquire it, perform reads/writes or MMIO, then release/free it. Direct read/write helpers internally use area allocation and caching.

## Dependencies
It includes Linux type, character, and size definitions. Implementations are split across `nfp_cppcore.c`, `nfp_cpplib.c`, `nfp_resource.c`, `nfp_mutex.c`, and `nfp6000_pcie.c`.

## Integration Points
This file is the main integration surface for nfpcore and NFP app code. Firmware metadata readers, NSP commands, resource locking, NIC DCB mapping, and runtime symbol access all depend on these APIs.

## Risks
CPP ID and interface encodings are ABI-like contracts with firmware and hardware. Misusing action/token/target combinations, failing to acquire areas before access, or ignoring return lengths can cause device access errors.

## Test/Build Signals
Compile coverage is broad because many NFP files include this header. Runtime signals include CPP model detection, resource acquisition, NSP command success, and successful mapped runtime symbol access.
