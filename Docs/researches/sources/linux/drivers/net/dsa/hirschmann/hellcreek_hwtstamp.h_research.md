# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.h

## Purpose
`hellcreek_hwtstamp.h` declares the Hellcreek hardware timestamping interface and timestamp register constants shared between the main DSA driver, the hwtstamp implementation, and the PTP implementation.

## Important APIs and data structures
- RX/TX timestamp status/data registers are defined for ports 1 and 2 in hardware naming: `PR_TS_RX_P1_*`, `PR_TS_TX_P1_*`, `PR_TS_RX_P2_*`, and `PR_TS_TX_P2_*`.
- Status bits are `PR_TS_STATUS_TS_AVAIL` and `PR_TS_STATUS_TS_LOST`.
- `SKB_PTP_TYPE(__skb)` stores a PTP classification value in `skb->cb`.
- `TX_TSTAMP_TIMEOUT` limits polling for TX timestamps to 40 ms.
- Prototypes export hwtstamp set/get, RX/TX DSA timestamp hooks, timestamp capability reporting, auxiliary worker, setup, and free functions.

## Control flow
The header has no runtime flow. Its constants drive the polling/read paths in `hellcreek_hwtstamp.c`, and its prototypes allow `hellcreek.c` to fill DSA ops and `hellcreek_ptp.c` to register auxiliary PTP work.

## Dependencies
The header depends on DSA types and shared `struct hellcreek` definitions from `hellcreek.h`. The prototypes also rely on kernel hwtstamp, skb, PTP clock, and netlink extack types being visible through included headers.

## Integration points
- Included by `hellcreek.c`, `hellcreek_hwtstamp.c`, and `hellcreek_ptp.c`.
- `hellcreek_hwtstamp_work()` is assigned to `ptp_clock_info.do_aux_work`.
- `SKB_PTP_TYPE()` links the RX DSA timestamp hook to later worker processing.

## Risks
- `SKB_PTP_TYPE()` uses the skb control buffer without a dedicated struct, so it can collide with other users if call ordering changes.
- Register names are hardware-port-specific and the implementation maps only switch user ports 2 and 3 to them.
- Timeout tuning is a balance between not leaking TX timestamp state and not dropping timestamps under scheduling latency.

## Test/build signals
Build signals come from all Hellcreek objects compiling together with DSA and PTP timestamp APIs. Runtime validation should confirm that the declared register constants match the hardware port mapping and that TX timeout behavior is observable when timestamp status never becomes available.
