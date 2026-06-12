# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/time_sync.h

## Purpose
`time_sync.h` defines the MLD time-sync state object and declares the configuration, deinitialization, frame interception, and firmware notification handlers for timing measurement/FTM support.

## Important APIs/Data Structures
`struct iwl_mld_time_sync_data` contains an RCU head, peer MAC address, active protocol mask, and `sk_buff_head` for pending frames awaiting firmware timestamps. Declared functions cover host-side configuration, firmware reconfiguration, teardown, frame capture, measurement notification handling, and confirmation notification handling.

## Control Flow
Consumers configure a peer/protocol set, pass candidate frames to `iwl_mld_time_sync_frame()`, and route firmware notifications to the handlers. Deinit clears the RCU pointer and purges pending frames.

## Dependencies
The header needs Ethernet address length, SKB queue types, `struct iwl_mld`, `struct sk_buff`, and `struct iwl_rx_packet` from surrounding kernel and driver headers.

## Integration Points
The state pointer lives on `struct iwl_mld` and is consumed by `time_sync.c`, frame RX/TX paths, and firmware notification routing. It also indirectly integrates with PTP adjustment state.

## Risks
The API exposes single-peer semantics through implementation rather than type constraints, so callers must handle `-ENOBUFS` from reconfiguration. Pending SKBs are owned by this subsystem once queued.

## Test/Build Signals
Compile coverage validates prototypes and struct visibility. There are no direct listed KUnit tests for this header.
