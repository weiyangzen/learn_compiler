# Research: sources/linux/include/net/can.h

## Purpose

This header defines CAN-specific skb extension data for the networking stack. It provides a compact structure used to carry metadata that is not part of the CAN frame payload itself.

## Important APIs/data structures

- `struct can_skb_ext` contains `can_iif`, the ifindex of the first interface where the CAN frame appeared.
- `can_framelen` caches the echo CAN frame length, used for byte queue limit accounting.
- `can_gw_hops` is a CAN gateway time-to-live hop counter.
- `can_ext_flags` stores CAN skb extension flags.

## Control flow

The header contains no functions. CAN receive, echo, and gateway paths attach or read this extension from skbs as frames move through the CAN stack. The fields preserve ingress interface identity, accounting length, and gateway hop state across forwarding or echo operations.

## Dependencies

The file only requires standard kernel integer aliases such as `u16` and `u8`, plus the including context that defines skb extension usage. It has a conventional include guard and no direct includes in this snapshot.

## Integration points

SocketCAN code can use `struct can_skb_ext` with skb extension mechanisms. CAN gateway logic uses the hop counter, echo/BQL logic uses cached frame length, and receive paths use the original interface index when a frame traverses virtual or gateway devices.

## Risks

Because the structure is shared metadata, inconsistent initialization can leak stale hop counts or frame lengths between skb reuse paths. Gateway code must update `can_gw_hops` to prevent unbounded forwarding loops. Accounting users must ensure `can_framelen` matches the echoed CAN frame type and length.

## Test/build signals

Build tests should compile CAN users that include this header. Runtime tests should cover CAN echo accounting, gateway forwarding with TTL decrement, original ingress ifindex preservation, and initialization of extension flags for newly created skbs.
