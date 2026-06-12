# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_ah.h

## Purpose
This header declares OCRDMA address-handle and MAD-processing entry points and defines userspace AH table bit encodings.

## Important APIs and Data Structures
Constants define the AH id mask, VLAN-valid mask/shift, and L3 type mask/shift used when exporting AH metadata to userspace. Function prototypes cover `ocrdma_create_ah()`, `ocrdma_destroy_ah()`, `ocrdma_query_ah()`, and `ocrdma_process_mad()`.

## Control Flow
The header has no runtime flow. Implementations in `ocrdma_ah.c` use these constants when packing AH id, VLAN validity, and L3 type into a userspace-visible AH table entry.

## Dependencies
The prototypes depend on RDMA core types such as `struct ib_ah`, `struct rdma_ah_init_attr`, `struct rdma_ah_attr`, `struct ib_device`, `struct ib_wc`, `struct ib_grh`, and `struct ib_mad`.

## Integration Points
OCRDMA verbs/provider code includes this header to register AH and MAD callbacks. Userspace ABI behavior depends on the bit layout constants matching the way `ocrdma_create_ah()` writes `pd->uctx->ah_tbl`.

## Risks
Changing masks or shifts breaks userspace interpretation of AH table entries. The AH id mask allows only the low 10 bits, so it must remain consistent with `OCRDMA_MAX_AH` and firmware AH allocation.

## Test and Build Signals
Build OCRDMA after changes and verify AH create/query/destroy callbacks link. Runtime user-verbs tests should validate AH table contents for regular, VLAN, and UDP-encapsulated paths.
