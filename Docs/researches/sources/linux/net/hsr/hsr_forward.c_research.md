# Research: sources/linux/net/hsr/hsr_forward.c

## Purpose
Implements HSR/PRP frame classification, tag/trailer insertion and removal, duplicate/drop policy, RedBox forwarding behavior, local delivery, and forwarding fan-out.

## Important APIs/Data Structures
- `struct hsr_frame_info` from `hsr_framereg.h` carries skb variants, source node, ingress port, sequence number, and classification flags.
- Public frame helpers: `hsr_forward_skb()`, `hsr_create_tagged_frame()`, `prp_create_tagged_frame()`, `hsr_get_untagged_frame()`, `prp_get_untagged_frame()`, `hsr_fill_frame_info()`, `prp_fill_frame_info()`, `hsr_drop_frame()`, and `prp_drop_frame()`.
- Protocol-specific callbacks in `hsr_device.c` call into these helpers.

## Control Flow
`hsr_forward_skb()` builds a frame descriptor with `fill_frame_info()`, registers ingress time, forwards through `hsr_forward_do()`, updates master/interlink TX stats, and frees all skb variants. Classification detects supervision frames, proxy supervision, node source, VLAN encapsulation, protocol-specific sequence extraction, SAN-origin standard frames, and local destination state.

Forwarding iterates all ports except ingress, skips invalid local/nonlocal destinations, handles hardware duplicate generation, consults duplicate-discard registration, handles supervision frames locally, applies protocol drop policy, creates tagged frames for slave ports or untagged frames for master/interlink, and either delivers to the master stack or transmits on the lower device.

HSR tag helpers insert/remove the HSR header and maintain checksum offsets. PRP helpers append/remove RCT trailers and set LAN id/LSDU size. RedBox logic prevents leaking HSR supervision to SANs and applies source/destination substitutions for interlink traffic.

## Dependencies
- Frame/node registry helpers from `hsr_framereg.c`.
- HSR/PRP packet layout helpers from `hsr_main.h`.
- Netdevice skb, VLAN, Ethernet, and offload feature flags.

## Integration Points
- `hsr_dev_xmit()` and slave receive handling call `hsr_forward_skb()`.
- Protocol ops select HSR vs PRP parsing, tagging, drop, and duplicate behavior.
- Frame registry supplies node lookup, address substitution, duplicate detection, and supervision merge handling.

## Risks
- Packet pointer manipulation with `skb_pull()`/`skb_push()` and VLAN offsets is fragile; length checks must stay ahead of header access.
- Hardware offload feature flags alter duplicate generation and tag insertion assumptions.
- `hsr_forward_skb()` nests `rcu_read_lock()` even though callers may already hold RCU; this is safe but makes lock expectations less obvious.
- Incorrect RedBox drop policy can either leak HSR frames to SANs or blackhole valid traffic.

## Test/Build Signals
- Built under `CONFIG_HSR`.
- PRP duplicate-discard KUnit tests indirectly exercise `prp_register_frame_out()` in the registry rather than full forwarding.
- Runtime stats increments and warnings signal drops and unexpected frame forms.
