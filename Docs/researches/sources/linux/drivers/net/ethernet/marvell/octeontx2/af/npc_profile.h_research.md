# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/npc_profile.h

## Purpose

`npc_profile.h` is a declarative parser and key-extraction profile for the Marvell OcteonTX2 RVU Admin Function NPC block. It defines the constants, parser-state names, layer flags, error codes, KPU CAM/action tables, layer-type defaults, and default MCAM key extraction profile that the AF driver can load or reference when configuring packet classification. The file does not implement procedural logic; its behavior is encoded in table entries consumed by surrounding NPC/KPU driver code.

The profile covers Ethernet, VLAN/QinQ/ETAG/DSA, MPLS, NSH, IPv4, IPv6 extension headers, TCP, UDP, SCTP, ICMP/ICMPv6, GRE, VXLAN, VXLAN-GPE, Geneve, GTP, ESP/AH, tunnel inner headers, and selected TCP/UDP application port classes. `NPC_KPU_PROFILE_VER` and the version extraction macros identify the profile ABI expected by the hardware/driver.

## Important APIs and Data Structures

- `NPC_KPU_PROFILE_VER`, `NPC_KPU_VER_MAJ`, `NPC_KPU_VER_MIN`, and `NPC_KPU_VER_PATCH` encode and decode the KPU profile version.
- Protocol constants such as `NPC_ETYPE_*`, `NPC_IPNH_*`, `NPC_UDP_PORT_*`, `NPC_TCP_PORT_*`, and bit masks for IPv4, IPv6, GRE, VXLAN-GPE, Geneve, GTP, TCP, and DSA are the match values used by the CAM tables.
- `KEX_LD_CFG(bytesm1, hdr_ofs, ena, flags_ena, key_ofs)` packs MCAM key load configuration fields into the format used by `struct npc_mcam_kex`.
- `NPC_PARSE_NIBBLE_INTF_RX` and `NPC_PARSE_NIBBLE_INTF_TX` select the parse-result nibbles used for RX and TX MCAM keys.
- `enum npc_kpu_parser_state` names all parser states from `NPC_S_NA` through `NPC_S_KPU16_*`; `NPC_S_LAST` is the sentinel and must remain last.
- Layer flag enums (`npc_kpu_la_uflag`, `npc_kpu_la_lflag`, `npc_kpu_lb_*`, `npc_kpu_lc_*`, `npc_kpu_ld_lflag`, `npc_kpu_le_lflag`, `npc_kpu_lf_*`, `npc_kpu_lg_uflag`, `npc_kpu_lh_*`) encode per-layer parse metadata and special cases such as unknown ethertypes, fragmentation, extension headers, GRE options, tunnel flags, and known L4 ports.
- `enum npc_kpu_err_code` and `enum NPC_ERRLEV_E` encode parse error causes and the parser layer/reporting level that detected them.
- `NPC_KPU_NOP_CAM` and `NPC_KPU_NOP_ACTION` are table filler macros for unused CAM/action slots.
- `ikpu_action_entries`, `kpu1_cam_entries` through `kpu16_cam_entries`, and `kpu1_action_entries` through `kpu16_action_entries` are static `__maybe_unused` arrays of `struct npc_kpu_profile_cam` and `struct npc_kpu_profile_action`.
- `npc_kpu_profiles` aggregates the sixteen KPU stage tables by size and pointer, using `ARRAY_SIZE`.
- `npc_lt_defaults` is a `struct npc_lt_def_cfg` mapping common feature concepts such as outer L2, VLAN, outer/inner IP, L4 protocols, IPsec, packet L2/IP, and ethertype extraction to default layer-id/layer-type matches.
- `npc_mkex_default` is a `struct npc_mcam_kex` named `"default"` with `MKEX_SIGN`, the KPU profile version, RX/TX key extraction mode selection, and per-interface/layer/layer-type load definitions.

The actual struct definitions and many `NPC_LID_*`, `NPC_LT_*`, `NIX_INTF_*`, `NPC_MCAM_KEY_*`, and parse nibble constants are external to this header.

## Control Flow

There is no C control flow in this file. Runtime flow is represented as hardware parser table transitions:

1. A packet enters a KPU stage in a parser state, beginning with initial parser/action entries and then layer-specific states.
2. The active `kpuN_cam_entries` table matches the current parser state and selected packet fields against value/mask pairs.
3. The matching CAM index selects the same-index `kpuN_action_entries` record.
4. The action records emit parse results, error level/code, layer id/type, flags, next parser state, and byte-offset advancement.
5. Later KPU stages continue from that next state, building the parse tree from outer L2/L3/L4 through tunnel and inner headers.
6. After parsing, `npc_lt_defaults` and `npc_mkex_default` define which parsed layer types and header bytes are used to build MCAM classification keys for RX and TX paths.

This means positional consistency between each CAM table and its action table is a key invariant: a CAM match must select the action intended for that exact slot.

## Dependencies

This header depends on kernel and driver declarations supplied by including translation units:

- Linux integer typedefs and attributes, including `u16`, `u64`, and `__maybe_unused`.
- `ARRAY_SIZE`.
- `struct npc_kpu_profile_cam`, `struct npc_kpu_profile_action`, `struct npc_kpu_profile`, `struct npc_lt_def_cfg`, and `struct npc_mcam_kex`.
- NPC layer-id and layer-type constants such as `NPC_LID_LA`, `NPC_LID_LH`, `NPC_LT_LA_ETHER`, `NPC_LT_LC_IP`, `NPC_LT_LH_TU_TCP`, and many related `NPC_LT_*` values.
- MCAM and exact-match constants such as `NPC_MCAM_KEY_X2`, `NPC_EXACT_NIBBLE_HIT`, and `NPC_PARSE_NIBBLE_*`.
- Interface constants `NIX_INTF_RX` and `NIX_INTF_TX`.

The file is protected by `NPC_PROFILE_H` include guards and contains no includes of its own, so it is designed to be included after the owning driver headers that define the required types and constants.

## Integration Points

- KPU profile programming code can consume `npc_kpu_profiles` to iterate all 16 parser stages and load their CAM/action entries.
- NPC flow-offload and classification setup can use `npc_lt_defaults` to translate common packet fields into layer-id/layer-type match locations.
- MCAM key extraction setup can use `npc_mkex_default` to configure RX/TX key layout for DMAC, ethertype, VLAN, IPv4/IPv6 address bytes, L4 ports, TX PF_FUNC, and selected HiGig2/FDSA fields.
- RX and TX paths are distinguished in `npc_mkex_default.keyx_cfg`; RX includes channel and exact-hit nibbles while TX only includes layer type nibbles LA through LE.
- The parser tables encode support boundaries for tunnel protocols and inner headers, so feature code adding a new flow key or packet type must align with these state, layer-type, and MCAM extraction definitions.

## Risks

- CAM/action array index drift is the largest correctness risk. Inserting, removing, or reordering an entry in one table without the corresponding entry in the paired table will silently change parser behavior.
- Numeric constants are hardware-facing ABI values. Changes to ethertype values, masks, state IDs, error codes, offsets, or `KEX_LD_CFG` packing can break classification even when the C code still compiles.
- `NPC_S_LAST`, `NPC_EC_LAST`, and `NPC_ERRLEV_ENUM_LAST` are sentinel values; adding enum members after them would break users that rely on the sentinel bounds.
- The header is `__maybe_unused` because table inclusion may vary by build path, but this also makes dead or stale table data less visible to compiler diagnostics.
- `npc_mkex_default` uses hard-coded byte offsets into packet headers and MCAM keywords. Any change in parser header-offset semantics or hardware key layout must be reflected here.
- The file has no local type declarations, so compile errors appear only in including C files. A local edit may look syntactically plausible while being incompatible with externally defined struct layout.

## Test and Build Signals

- A kernel build of the OcteonTX2 AF driver is the primary compile signal because this header depends on external driver structs and constants.
- Useful warnings include initializer-field count mismatches, enum/constant lookup failures, and integer truncation in table initializers.
- Runtime validation should exercise packet classification for the protocol families encoded here: plain Ethernet, VLAN/QinQ, IPv4/IPv6, TCP/UDP/SCTP/ICMP, IPv6 extensions/fragments, MPLS, NSH, GRE/NVGRE, VXLAN/VXLAN-GPE, Geneve, GTP, ESP/AH, and inner tunnel flows.
- MCAM flow tests should verify that `npc_mkex_default` extracts expected bytes for RX DMAC/ethertype/VLAN/IP/L4-port keys and TX PF_FUNC/DMAC/VLAN/IP/L4-port keys.
- Boundary tests should include unknown ethertypes/protocols, TTL or hop-limit zero, invalid TCP flag combinations, GRE option combinations, MPLS label-depth limits, and fragmented IPv4/IPv6 packets, since explicit error and flag codes exist for these cases.
