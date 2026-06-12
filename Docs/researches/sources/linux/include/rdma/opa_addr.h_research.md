# Research: sources/linux/include/rdma/opa_addr.h

## Purpose
This header provides Omni-Path Architecture address helpers that bridge OPA extended LIDs and GID/address-handle handling.

## Important APIs/Data Structures
Constants include `OPA_SPECIAL_OUI`, `OPA_MAKE_ID`, `OPA_TO_IB_UCAST_LID`, `OPA_GID_INDEX`, `OPA_MCAST_NR`, and `OPA_COLLECTIVE_NR`. Inline helpers include `ib_is_opa_gid`, `opa_get_lid_from_gid`, `opa_is_extended_lid`, `opa_get_mcast_base`, and `rdma_is_valid_unicast_lid`.

## Control Flow
The helpers inspect GID interface IDs for the OPA special OUI, extract embedded 32-bit LIDs, check whether LIDs exceed IB multicast base limits, compute multicast bases from top-bit counts, and validate AH destination LIDs according to IB or OPA address type.

## Dependencies
It depends on `rdma/opa_smi.h`, which brings in MAD/SMI constants and verbs address-handle helpers. It also uses endian conversion and `IB_MULTICAST_LID_BASE`.

## Integration Points
OPA-capable address handle validation, path selection, and management code use these helpers when translating between IB-compatible addresses and OPA extended LID formats.

## Risks
Incorrect OPA GID detection or LID extraction can route traffic to the wrong destination. `rdma_is_valid_unicast_lid` must match the AH type; using IB thresholds for OPA or vice versa rejects valid paths or accepts multicast/permissive LIDs as unicast.

## Test/Build Signals
Signals include OPA provider builds, AH validation tests for IB and OPA types, GID table entries containing special OUI values, extended LID multicast boundary cases, and management traffic using permissive and multicast LIDs.
