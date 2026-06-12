# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_wwan.h

## Purpose
Declares the IOSM WWAN interface used by IMEM and driver lifecycle code. It exposes initialization, deinitialization, downlink receive, and TX flow-control functions while keeping `struct iosm_wwan` opaque.

## Important APIs/Data Structures
APIs are `ipc_wwan_init`, `ipc_wwan_deinit`, `ipc_wwan_receive`, and `ipc_wwan_tx_flowctrl`. The opaque `struct iosm_wwan` represents the registered WWAN root and active mux session netdevs. Function arguments include `struct iosm_imem`, `struct device`, `struct sk_buff`, a DSS flag, and mux interface IDs.

## Control Flow
The header supports lifecycle flow where IMEM allocates/registers WWAN state during probe, calls receive for modem downlink packets, calls TX flow control when the modem blocks or unblocks sessions, and deinitializes during removal.

## Dependencies
Depends on IOSM IMEM types, Linux device and SKB types, and WWAN core indirectly through the implementation.

## Integration Points
Included by IOSM channel/IMEM code that delivers data-plane packets and responds to modem flow-control notifications. The netdev-facing implementation remains hidden in `iosm_ipc_wwan.c`.

## Risks
The `dss` argument is documented for non-IP interface IDs but the implementation does not use it, so future users need to verify DSS semantics before relying on this API. Caller-provided `if_id` must be in the mux session range or packets are dropped.

## Test/Build Signals
Compilation validates API consumers. Runtime validation should pair IMEM receive paths with WWAN netdev creation and confirm flow-control calls affect the expected session queue.
