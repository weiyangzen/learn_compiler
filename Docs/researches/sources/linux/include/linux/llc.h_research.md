# Research: sources/linux/include/linux/llc.h

## Purpose
Provides the kernel-facing IEEE 802.2 LLC user-interface constants and socket-buffer control-block accessor.

## Important APIs/Data Structures
Defines dynamic SAP allocation range constants `LLC_SAP_DYN_START`, `LLC_SAP_DYN_STOP`, and `LLC_SAP_DYN_TRIES`. `llc_ui_skb_cb(__skb)` casts the beginning of `skb->cb` to `struct sockaddr_llc`.

## Control Flow
No executable control flow is present. Users select dynamic SAP values within the defined range and store/retrieve LLC address metadata in socket buffer control blocks through the macro.

## Dependencies
Includes `uapi/linux/llc.h`, which supplies `struct sockaddr_llc` and user-visible LLC definitions.

## Integration Points
Used by LLC networking code and socket operations to attach LLC addressing metadata to packets.

## Risks
`skb->cb` is shared scratch space; users must coordinate ownership and size assumptions. Dynamic SAP retry/range constants must match LLC allocation policy.

## Test/Build Signals
Build coverage comes from LLC protocol code. Runtime signals include correct SAP allocation behavior and valid LLC socket address propagation through packet paths.
