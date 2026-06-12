# Research: sources/linux/include/linux/kho/abi/memfd.h

## Purpose
This header defines the memfd live-update serialization ABI used to preserve memfd file state across KHO/LUO handover.

## Important APIs/Data Structures
Folio flags `MEMFD_LUO_FOLIO_DIRTY` and `MEMFD_LUO_FOLIO_UPTODATE` capture whether a folio contains user data and whether it has been zeroed/up-to-date. `struct memfd_luo_folio_ser` stores a 52-bit PFN, 12-bit flags field, and file index.
`MEMFD_LUO_ALL_SEALS` lists seal bits supported by this ABI. `struct memfd_luo_ser` stores file position, file size, seals, flags, number of folios, and a `struct kho_vmalloc` descriptor for the folio array. `MEMFD_LUO_FH_COMPATIBLE` names the handler ABI.

## Control Flow
During preservation, memfd code serializes file metadata and folio descriptors into preserved memory, with the folio array referenced through a KHO vmalloc descriptor. Restoration validates the compatible string, recreates file state, restores seals and size/position, and maps folios by PFN/index and flags.

## Dependencies
It depends on Linux types, KHO vmalloc serialization from `kexec_handover.h`, seal constants, and LUO file handler registration outside this header.

## Integration Points
This ABI is a LUO file-handler payload for memfd/shmem-backed files and uses KHO for preserving the descriptor memory and folio array.

## Risks
Bitfield layout and packed structure layout are ABI-sensitive. New seal support requires updating `MEMFD_LUO_ALL_SEALS` and bumping the compatibility string. Non-dirty and not-up-to-date folios require careful zeroing/restoration semantics.

## Test/Build Signals
Tests should cover dirty/clean folios, sparse indexes, all supported seals, large folio arrays through KHO vmalloc, position/size restoration, and rejection of unsupported seal or compatible versions.
