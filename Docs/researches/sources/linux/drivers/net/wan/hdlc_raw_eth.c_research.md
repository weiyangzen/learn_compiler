# Research: sources/linux/drivers/net/wan/hdlc_raw_eth.c

## Purpose
`hdlc_raw_eth.c` provides Ethernet emulation over raw HDLC. It lets an HDLC link appear as an Ethernet netdevice, using normal Ethernet type translation and Ethernet frame padding before passing packets to the HDLC hardware driver.

## Important APIs/data structures
The module registers a `struct hdlc_proto` with `eth_type_trans`, custom `eth_tx`, and `raw_eth_ioctl`. Settings are stored as `raw_hdlc_proto` in `hdlc->state`. The configured netdevice is converted with `ether_setup()` and a random hardware address.

## Control flow
`raw_eth_ioctl()` validates admin privileges and down state, reads user settings, defaults encoding/parity to NRZ and CRC16 PR1 CCITT, calls hardware `attach`, attaches this protocol, saves settings, preserves `tx_queue_len` across `ether_setup()`, clears `IFF_TX_SKB_SHARING`, sets a random Ethernet address, notifies type change, and clears dormant state. Transmit pads frames to `ETH_ZLEN` if necessary, expanding tailroom atomically when needed, then calls the hardware `hdlc->xmit`.

## Dependencies
It depends on the HDLC core, Ethernet helpers, skb head expansion/padding primitives, netdevice type-change notifiers, user-copy helpers, and WAN ioctl structures.

## Integration points
The protocol is selected as `IF_PROTO_HDLC_ETH` through `hdlc_ioctl()`. After setup, normal Ethernet upper-layer behavior uses `eth_type_trans` while the underlying HDLC hardware still handles physical transmission.

## Risks
Padding may fail under atomic allocation pressure, incrementing TX drops. `ether_setup()` rewrites many netdevice fields, so the generic HDLC detach path must later restore HDLC defaults. Random MAC assignment may matter for deployments expecting stable addresses.

## Test/build signals
Signals include successful `IF_PROTO_HDLC_ETH` configuration, device conversion to Ethernet semantics, minimum-length Ethernet padding on TX, valid random MAC assignment, and restoration of HDLC fields when the protocol is detached.
