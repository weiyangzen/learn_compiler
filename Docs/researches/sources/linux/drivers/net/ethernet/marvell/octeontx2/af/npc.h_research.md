# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/npc.h

## Purpose

`npc.h` defines the shared data model for the OcteonTX2 RVU NPC packet parser, key extraction, KPU profile, MCAM key profile, NIX action formats, VLAN tag action masks, and MCAM rule bookkeeping. It is a header-only contract used by NPC parser/profile programming code and flow/classification management code.

## Important APIs and Data Structures

- `SET_KEX_LD()` and `SET_KEX_LDFLAGS()` are write helper macros for NPC key extraction register programming.
- `enum NPC_LID_E` and the `npc_kpu_l*_ltype` enums define parser layer IDs and layer types from L2 through tunneled L4.
- `enum npc_pkind_type` names reserved RX/TX port-kind values for LBK, CPT, custom L2, HiGig, EDSA, and default NIX TX handling.
- `enum key_fields` assigns stable IDs to extractable packet fields and metadata such as MACs, VLANs, IP addresses, protocols, ports, SPI, MPLS, channel, PF_FUNC, errors, layer types, and VLAN tag aliases.
- `struct npc_kpu_profile_cam`, `struct npc_kpu_profile_action`, and `struct npc_kpu_profile` model loadable KPU parser CAM/action profile entries.
- `struct npc_kpu_cam`, `struct npc_kpu_action0`, `struct npc_kpu_action1`, `struct npc_kpu_pkind_cpi_def`, `struct nix_rx_action`, and `struct nix_tx_action` represent hardware register bitfields with endian-specific layout.
- `struct npc_mcam_kex`, `struct npc_kpu_profile_fwdata`, and related `npc_lt_def*` structs describe firmware/profile data for parser and MCAM extraction setup.
- `struct rvu_npc_mcam_rule` stores one programmed MCAM rule, including packet/mask, interface, action, VLAN tag action, owner, entry/counter IDs, channel metadata, and list linkage.

## Control Flow

- The header has no executable control flow beyond register-write macros.
- Typical use is: select a KPU layer/ltype definition, load profile CAM/action entries, program key extraction registers from `npc_mcam_kex`, then create `rvu_npc_mcam_rule` entries with NIX RX/TX actions.
- Endian-specific bitfield layouts let code serialize register values by filling C structs that match hardware register bit positions.

## Dependencies

- Relies on constants and types supplied by surrounding RVU/NPC headers, such as `NPC_AF_INTFX_LIDX_LTX_LDX_CFG`, `NPC_MAX_INTF`, `NPC_MAX_LD`, `NPC_MAX_LID`, `NPC_MAX_LT`, `NPC_MAX_LFL`, `MKEX_NAME_LEN`, `struct flow_msg`, and `struct list_head`.
- Uses Linux bit macros such as `BIT_ULL()` and `GENMASK_ULL()` expected to be available through including compilation units.
- The register-write macros assume local variables named `rvu` and `blkaddr`.

## Integration Points

- NPC AF initialization and profile loading code consumes the enums, profile structures, and `SET_KEX_*` macros to program parser and key extraction hardware.
- NIX/RVU flow rule code uses `struct rvu_npc_mcam_rule`, `struct nix_rx_action`, and `struct nix_tx_action` to bind classifier matches to receive/transmit actions.
- The key field enum is an ABI-like internal contract between flow parsing, key extraction configuration, and MCAM rule construction.
- VLAN tag action masks integrate NPC classification results with NIX receive/transmit VLAN tag insertion, stripping, or replacement behavior.

## Risks

- Comments explicitly warn not to reorder certain IPv4/IPv6 and L4 ltype values because RSS/flow tag and checksum logic depends on their bit patterns.
- C bitfield register structs are compiler- and endian-sensitive; the file handles endian order but still requires careful validation against generated register values.
- Packed firmware/profile structures contain flexible payloads; parsing code must validate sizes before walking dynamic arrays.
- `SET_KEX_LD()` and `SET_KEX_LDFLAGS()` depend on local `rvu` and `blkaddr` identifiers, similar to the MCS register macro style.
- Key field IDs are stable integration points; inserting new values in the wrong place can break extraction profiles or rule interpretation.

## Test and Build Signals

- Compile signals include successful inclusion from NPC implementation files that define all external constants and local macro variables expected by the helper macros.
- Profile-loading tests should validate KPU signature/name/version handling, dynamic CAM/action entry sizing, and MCAM key extraction register programming.
- Rule tests should verify `nix_rx_action` and `nix_tx_action` encode correct op, PF_FUNC, index, match ID, and flow-key fields on both endian configurations.
- Regression tests should cover RSS-relevant ltype values, VLAN tag action masks, IPsec SPI extraction definitions, and MCAM rule owner/counter bookkeeping.
