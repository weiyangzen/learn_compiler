# Research: sources/linux/net/mac802154/rx.c

## Purpose
`rx.c` implements mac802154 receive handling: IRQ-safe packet enqueueing, tasklet-consumed frame parsing, monitor delivery, software FCS checks, subinterface filtering, LLSEC decrypt, and MAC command/beacon worker dispatch.

## Important APIs/Data Structures
- Public entry points: `ieee802154_rx()` and exported `ieee802154_rx_irqsafe()`.
- Workers: `mac802154_rx_beacon_worker()` and `mac802154_rx_mac_cmd_worker()`.
- Internal helpers parse headers into `mac_cb(skb)`, deliver data frames, clone frames for active subinterfaces, and clone monitor frames.
- `struct cfg802154_mac_pkt` carries queued beacon/MAC command skbs plus scan channel metadata.

## Control Flow
- IRQ-safe RX initializes MAC control block LQI, marks packet type, queues the skb, and schedules the tasklet.
- Core RX appends a checksum if hardware omitted it, sends clones to monitor interfaces, optionally validates software FCS, trims FCS, and dispatches cloned packets to non-monitor interfaces.
- Per-subinterface handling performs scan/filtering checks, classifies packet type by destination address, decrypts through LLSEC, updates RX stats, and routes beacons/MAC commands/data to their handlers.
- MAC command worker decodes command ID and dispatches beacon request, association response/request, or disassociation notification logic.

## Dependencies
- Uses CRC-CCITT, unaligned helpers, netdevice receive APIs, IEEE 802.15.4 header helpers, cfg802154 scan/beacon state, and `mac802154_llsec_decrypt()`.
- Depends on scan/association functions from `scan.c`.

## Integration Points
- `main.c` tasklet calls `ieee802154_rx()` after driver IRQ-safe enqueueing.
- Beacon and MAC command paths enqueue work on `local->mac_wq`.
- Data frames enter the normal networking stack via `netif_receive_skb()`.

## Risks
- Multiple cloned skb paths require careful ownership; failed or ignored paths must free clones without freeing the original too early.
- Security decrypt currently happens before netif delivery, with a TODO noting monitor/wireshark header visibility mismatch.
- Filtering is split between hardware filtering levels and software checks, so incorrect `required_filtering` state can drop or accept unexpected frames.

## Test/Build Signals
- Runtime debug logs show parse details and decrypt failures.
- No direct tests in this file; receive behavior is indirectly exercised through scan/MAC command paths.
