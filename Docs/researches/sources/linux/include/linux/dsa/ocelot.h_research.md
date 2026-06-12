# Research: sources/linux/include/linux/dsa/ocelot.h

## Purpose
This header defines Ocelot/Felix DSA tag metadata, injection/extraction header bit helpers, deferred transmit state, and VLAN/PTP helper logic.

## Important APIs/data structures
- `struct ocelot_skb_cb` stores per-skb clone, PTP class/time, timestamp low bits, PTP command, and timestamp ID.
- Tag constants define injection/extraction tag length, prefix lengths, tag types, and rewrite operations.
- Inline helpers use `packing()` to extract fields from extraction headers and set fields in injection headers, including rewrite value, length, source port, QoS, tag type, VLAN TCI, bypass, destination, and source.
- `struct felix_deferred_xmit_work` and `struct ocelot_8021q_tagger_data` support deferred transmit and 802.1Q tagger private operations.
- `ocelot_ptp_rew_op()` computes PTP rewrite operation bits for two-step/origin timestamping.
- `ocelot_xmit_get_vlan_info()` determines VLAN TCI and tag type for injected frames under VLAN-aware bridges.

## Control flow
Transmit paths prepare an injection header by packing destination/source/QoS/VLAN/PTP fields, possibly stripping VLAN payload tags into the DSA tag for VLAN-aware bridges. PTP two-step flows use skb control-block clone metadata to include timestamp IDs. Receive paths parse extraction headers with the unpack helpers. Deferred transmit work carries the target DSA port and skb.

## Dependencies
The header depends on bridge/VLAN helpers, kthread work, bit packing, skb APIs, and DSA types. It also uses RCU when reading bridge PVIDs.

## Integration points
It connects Ocelot/Felix switch drivers, DSA taggers, bridge VLAN state, skb metadata, and PTP timestamping behavior.

## Risks
The injection/extraction bit positions are hardware ABI; wrong packing ranges corrupt tags. `skb->cb` sharing must be coordinated. VLAN-aware bridge handling mutates the skb by removing a VLAN tag when present, so callers must ensure this is expected. PTP rewrite depends on clone and timestamp ID lifetime.

## Test/build signals
Build coverage comes from Ocelot/Felix DSA tagger code. Runtime signals include correct source-port extraction, expected egress port selection, VLAN classification under bridge modes, and valid PTP TX/RX timestamp behavior.
