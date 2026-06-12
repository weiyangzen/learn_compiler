# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/match.c

## Purpose
This file compiles Linux `flow_rule` match keys into the NFP Flower firmware key and mask byte layout. It handles base metadata, ingress port, Ethernet/MPLS, VLAN/QinQ, L3/L4 fields, tunnel keys, GRE/VXLAN/Geneve tunnel headers, Geneve options, and tunnel endpoint reference tracking.

## Important APIs/Data Structures
- Public compilers include `nfp_flower_compile_meta()`, `nfp_flower_compile_tci()`, `nfp_flower_compile_ext_meta()`, `nfp_flower_compile_port()`, `nfp_flower_compile_mac()`, `nfp_flower_compile_mpls()`, `nfp_flower_compile_tport()`, `nfp_flower_compile_vlan()`, `nfp_flower_compile_ipv4()`, `nfp_flower_compile_ipv6()`, and tunnel-specific compile helpers.
- `nfp_flower_compile_flow_match()` is the file's top-level entry point. It writes `nfp_flow->unmasked_data` and `nfp_flow->mask_data` according to `struct nfp_fl_key_ls`.
- The code emits firmware structures from `cmsg.h`, such as `nfp_flower_meta_tci`, `nfp_flower_ext_meta`, `nfp_flower_in_port`, `nfp_flower_mac_mpls`, `nfp_flower_vlan`, `nfp_flower_ipv4`, `nfp_flower_ipv6`, and tunnel variants.
- Flow dissector match wrappers such as `flow_match_vlan`, `flow_match_ipv4_addrs`, `flow_match_tcp`, and `flow_match_enc_keyid` provide the Linux-side key/mask inputs.

## Control Flow
- `nfp_flower_compile_flow_match()` clears the key and mask buffers, determines QinQ support, then writes fixed sections in firmware order: metadata/TCI, optional extended metadata, port, MAC/MPLS, transport ports, IPv4 or IPv6, QinQ VLAN, tunnel header, and optional Geneve options.
- Each field compiler only writes data for present dissector keys and combines `key & mask` into the unmasked key while OR-ing the mask into the mask buffer.
- Tunnel compilation stores exact tunnel destination addresses in `nfp_flow`. IPv4 destinations are added to the IPv4 offload list, while IPv6 destinations allocate or reference an `nfp_ipv6_addr_entry`.
- At the end, the compiled key length is checked against `NFP_FLOWER_KEY_MAX_LW`.

## Dependencies
- Includes `linux/bitfield.h`, `net/pkt_cls.h`, `cmsg.h`, and `main.h`.
- Relies on Linux flow dissector helpers, endian conversion helpers, TCP flag constants, VLAN/MPLS field masks, and NFP Flower firmware layout constants.
- Calls `nfp_flower_get_port_id_from_netdev()`, `nfp_tunnel_add_ipv4_off()`, and `nfp_tunnel_add_ipv6_off()` for ingress and tunnel endpoint integration.

## Integration Points
- Called by `offload.c` after `nfp_flower_calculate_key_layers()` has decided which sections and size the key must contain.
- The compiled buffers feed `metadata.c` for mask ID allocation and `offload.c` for firmware flow add/mod/delete messages.
- Tunnel address side effects integrate with `tunnel_conf.c`, which keeps firmware tunnel endpoint lists in sync.

## Risks
- The layout order must match the key-layer calculation and firmware parser exactly; adding a layer in one path without the other corrupts all following fields.
- Many field writes are incremental OR operations. Reusing uncleared buffers or overlapping masks can produce stale match bits.
- Tunnel destination references are side effects of match compilation; error paths in callers must release IPv6 references or delete IPv4 offload entries.
- `nfp_flower_compile_port()` rejects zero non-tunnel ingress port IDs, so invalid representor/internal-port mappings surface as offload failures.
- MPLS support is limited to one LSE and GRE is treated as NVGRE with Ethernet payload type.

## Test/Build Signals
- Build signals include type compatibility with flow dissector structs and firmware layout structs.
- TC flower rules exercising VLAN, QinQ, IPv4, IPv6, TCP flags, MPLS, VXLAN, Geneve, Geneve options, GRE, and tunnel IPv6 provide behavioral coverage.
- Expected negative signals are extack messages for invalid ingress port, unsupported MPLS LSE depth, overlong key, and failed IPv6 tunnel endpoint offload.
