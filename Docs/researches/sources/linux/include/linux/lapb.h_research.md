# Research: sources/linux/include/linux/lapb.h

## Purpose
`lapb.h` declares the public in-kernel interface to the LAPB module, a Link Access Procedure Balanced implementation used by X.25-style networking code.

## Important APIs/Data Structures
Status constants include `LAPB_OK`, `LAPB_BADTOKEN`, `LAPB_CONNECTED`, `LAPB_NOTCONNECTED`, and related error/status values. Mode constants cover standard versus extended operation, SLP/MLP, and DTE/DCE. `struct lapb_register_struct` provides callbacks for connect/disconnect confirmations and indications, data indication, and data transmit. `struct lapb_parms_struct` exposes timers, retry counts, window, state, and mode.

## Control Flow
Drivers register callbacks with `lapb_register()`, configure parameters with `lapb_getparms()` and `lapb_setparms()`, request connection or disconnection, and pass outbound or received skb data through `lapb_data_request()` and `lapb_data_received()`. The LAPB core calls registered callbacks as state changes or packets need delivery.

## Dependencies
It depends on `struct sk_buff`, timer support, and `struct net_device`. The implementation is in the networking stack outside this header.

## Integration Points
WAN and X.25 network device drivers use this API to outsource LAPB state-machine handling while retaining device-specific packet transmit and receive hooks.

## Risks
Callback ownership and skb lifetime are important; `data_indication` and `data_transmit` must agree with LAPB core expectations. Timer and state fields exposed through parameters can destabilize protocol behavior if set inconsistently.

## Test/Build Signals
Build coverage comes from LAPB and dependent WAN/X.25 configurations. Runtime signals include LAPB connect/disconnect negotiation, retransmission timeout handling, window-size behavior, and skb leak/error-path tests.
