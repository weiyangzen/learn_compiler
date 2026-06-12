# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/cmsg.h

## Purpose
`flower/cmsg.h` defines the NFP Flower firmware wire formats for match keys, action blocks, control messages, and encoded port identifiers. It also declares the Flower CMSG allocation/TX/RX helper APIs.

## Important APIs/data structures
Layer bit definitions such as `NFP_FLOWER_LAYER_*` and `NFP_FLOWER_LAYER2_*` describe which key blocks are present. Match structures include metadata/TCI, extended metadata, ingress port, MAC/MPLS, VLAN, transport ports, IPv4/IPv6, UDP tunnel, GRE tunnel, and Geneve option layouts.

Action opcodes and structures describe firmware action list entries: output, push/pop VLAN, LAG pre-action, pre-tunnel, set tunnel, push Geneve options, MPLS push/pop/set, set Ethernet, set IPv4/IPv6, set TCP/UDP ports, and meter.

Control messages use `struct nfp_flower_cmsg_hdr` with version and type. Message types include flow add/mod/del/stats, LAG config, port reify, MAC representor inventory, port mod, merge hints, tunnel neighbor/route messages, QoS, and pre-tunnel rules.

Inline helpers encode physical, PCIe, and internal port IDs and classify tunnel netdevs/offloadable netdevs. Declared APIs include CMSG allocation, MAC representor construction, portmod/portreify TX, and RX processing.

## Control flow
This header is mostly declarative. The inline flow is limited to port-ID packing/unpacking helpers, SKB payload pointer/length helpers, tunnel type checks, and netdev-offload classification for OVS and tunnel devices.

## Dependencies
It depends on kernel bitfield helpers, SKB types, Geneve/GRE/VXLAN netdev helpers, NFP app definitions, and NFP CPP declarations. Many structures are firmware ABI and are consumed by `action.c`, `cmsg.c`, `match.c`, `conntrack.c`, `lag_conf.c`, and tunnel/QoS code.

## Integration points
Flower flow compilation uses these structures to build `nfp_fl_payload` keys and actions. App lifecycle and representor code use the port-ID encoders. Control-message dispatch uses the CMSG type enum. LAG and tunnel code share pre-action and tunnel data structures.

## Risks
The structures encode firmware ABI, so padding, endianness, field widths, and opcode values must stay stable. Port-ID bitfield assignments determine representor lookup and output actions; mistakes can send traffic to the wrong firmware port. Maximum sizes such as `NFP_FL_MAX_A_SIZ`, Geneve option limits, and workqueue queue length are hard constraints used by multiple files.

## Test/build signals
Build signals are broad because many Flower files include this header. Runtime signals include successful parsing/encoding of control messages, correct port ID resolution for physical/PF/VF/internal/tunnel/LAG ports, and correct action/match sizes in compiled flow payloads.
