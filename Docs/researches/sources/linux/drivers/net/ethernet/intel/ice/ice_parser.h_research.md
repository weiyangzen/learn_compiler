# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_parser.h

## Purpose

`ice_parser.h` defines the software representation of the ice receive parser tables, parser runtime state, parser results, and FXP profile output. It also declares the parser lifecycle, execution, configuration, matching, flag, and profile APIs implemented across `ice_parser.c` and `ice_parser_rt.c`.

## Important APIs/Data Structures

- Section entry-size constants describe DDP/package layouts for IMEM, metadata init, CAM, Boost TCAM, labels, marker/protocol groups, flag redirect, and XLT key builders.
- `struct ice_imem_item` represents parser program instructions, Boost overrides, next-protocol key builder, parse-graph key builder, and three ALUs.
- `struct ice_metainit_item` captures initial TSR, header offset, program counter, parse graph root node, control domain, optional GPR initializers, and initial flags.
- `struct ice_pg_cam_item`, `struct ice_pg_nm_cam_item`, and `struct ice_pg_cam_action` model parse graph matches and transitions.
- `struct ice_bst_tcam_item` and `struct ice_lbl_item` model Boost TCAM entries and semantic labels such as DVM/SVM/VXLAN/Geneve/eCPRI.
- `struct ice_parser_rt` stores mutable runtime registers, packet buffer, keys, pending updates, markers, protocol presence, and offsets.
- `struct ice_parser_result` contains PTYPE, protocol-offset pairs, parser flags, packet flags, and block-specific flags.
- `struct ice_parser` owns all loaded tables plus one runtime instance.
- `struct ice_parser_profile` contains field vectors, key-builder flags/masks, and a PTYPE bitmap.

## Control Flow

This header does not implement runtime control flow, but its types define the parser pipeline. A caller creates `struct ice_parser`, configures DVM/tunnels if needed, calls `ice_parser_run()` on a packet, receives `struct ice_parser_result`, and may then call `ice_parser_profile_init()` to build a block-specific FXP profile.

## Dependencies

- Requires kernel types and macros such as `u8`, `u16`, `u32`, `u64`, `bool`, `BITS_PER_BYTE`, `DECLARE_BITMAP`, and `struct_group_attr`.
- References `struct ice_hw`, `enum ice_block`, and `ICE_FLOW_PTYPE_MAX` from other driver headers.
- The API is implemented by `ice_parser.c` and `ice_parser_rt.c`.

## Integration Points

- `ice_parser.c` uses these definitions to allocate and populate package-derived parser tables.
- `ice_parser_rt.c` uses runtime state constants and structs to emulate parser execution over packet bytes.
- Flow classification/profile code can consume `struct ice_parser_profile` to program switch, ACL, Flow Director, or RSS matching.
- Tunnel and VLAN mode control paths use the label types and public setters to adjust parser behavior.

## Risks

- Constants encode hardware/package layout and table sizes; incorrect values break binary section decoding.
- `struct_group_attr(..., __packed, ...)` is part of the CAM key comparison contract; changing layout can break `memcmp()` based matching.
- `ICE_PARSER_MAX_PKT_LEN`, protocol-offset limits, and field-vector limits constrain runtime/profile behavior.
- Runtime has a single `struct ice_parser_rt` embedded in `struct ice_parser`, so callers must avoid concurrent `ice_parser_run()` on the same parser unless externally serialized.

## Test/Build Signals

- Compile tests should cover all users of this header because it exposes many cross-file structures and function prototypes.
- Layout-sensitive tests or static assertions are useful for packed CAM key and table-size expectations.
- Parser runtime tests should validate that public constants match expected PTYPE, protocol-offset, flag, and field-vector limits.
