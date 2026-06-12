# Research: sources/linux/drivers/net/wan/hdlc_raw.c

## Purpose
`hdlc_raw.c` implements raw IP-over-HDLC support for the generic HDLC framework. It configures line encoding/parity and treats every received HDLC frame as IPv4.

## Important APIs/data structures
The module registers one `struct hdlc_proto` with `type_trans` and `ioctl` callbacks. Configuration is stored as `raw_hdlc_proto` in `hdlc->state`. `raw_type_trans()` always returns `ETH_P_IP`.

## Control flow
`raw_ioctl()` handles `IF_GET_PROTO` by returning `IF_PROTO_HDLC` and copying saved raw settings. For `IF_PROTO_HDLC`, it checks `CAP_NET_ADMIN`, refuses changes while the device is up, copies settings from userspace, fills default encoding/parity with NRZ and CRC16 PR1 CCITT, calls the hardware `hdlc->attach`, attaches this protocol, saves the settings, sets the device type to `ARPHRD_RAWHDLC`, notifies post type change, and marks the device non-dormant.

## Dependencies
The file depends on the generic HDLC core, netdevice notifier/type APIs, skb protocol constants, user-copy helpers, and WAN ioctl definitions.

## Integration points
Hardware drivers provide `hdlc->attach` and `hdlc->xmit`; this protocol contributes only receive type translation and ioctl handling. It is registered with `register_hdlc_protocol()` and reached through `hdlc_ioctl()`.

## Risks
All inbound frames are classified as IPv4, so non-IP or malformed payloads are handed upward as IP. There is no protocol-private receive validation and no custom transmit header creation. Configuration is blocked only while `IFF_UP`, so callers must respect the generic HDLC lifecycle.

## Test/build signals
Signals include successful module load, `IF_PROTO_HDLC` configuration through `sethdlc`, correct defaulting of encoding/parity, `ARPHRD_RAWHDLC` device type, and IPv4 receive classification.
