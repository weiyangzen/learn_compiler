# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ddp.h

## Purpose

`ice_ddp.h` defines the ICE DDP package binary format contract and exported APIs for package initialization, section enumeration, package update buffers, switch field-vector access, and Tx topology configuration. It is the structural map used by `ice_ddp.c` and by feature code that consumes or builds package sections.

## Important APIs and Data Structures

- Version and format constants: supported package version `1.3`, package format `1.0.0.0`, package count, buffer size, section offset/size/count limits, and metadata bit.
- `enum ice_ddp_state` enumerates success and detailed package-load failure states, including already-loaded variants, firmware mismatch, invalid file, version too high/low, signature invalid, revision too low, load error, and generic error.
- Package layout structures: `struct ice_pkg_hdr`, `struct ice_generic_seg_hdr`, `struct ice_seg`, `struct ice_nvm_table`, `struct ice_buf`, `struct ice_buf_table`, `struct ice_run_time_cfg_seg`, `struct ice_global_metadata_seg`, `struct ice_sign_seg`, `struct ice_section_entry`, and `struct ice_buf_hdr`.
- Section IDs define switch, ACL, Flow Director, RSS, parser, label, and runtime topology sections.
- Field-vector and lookup structures: `struct ice_fv_word`, `struct ice_fv`, `struct ice_sw_fv_section`, and `struct ice_sw_fv_list_entry`.
- Parser metadata structures: labels, boost TCAM, marker PTYPE TCAM, XLT tables, and profile redirect sections.
- Buffer builder/enumerator structures: `struct ice_buf_build` and `struct ice_pkg_enum`.
- Exported prototypes include AQ upload/update helpers, package buffer builder helpers, section/entry enumerators, and `ice_cfg_tx_topo()`.

## Control Flow

The header defines data layout and exported function contracts rather than implementing flow. Its structures support `ice_ddp.c` flow: validate package header and segment offsets, locate an ICE segment, enumerate section entries with `struct ice_pkg_enum`, build update buffers with `struct ice_buf_build`, and send package data via AQ commands.

## Dependencies

- Includes `ice_type.h` for `struct ice_hw`, package version/name definitions, protocol IDs, and related ICE types.
- Uses Linux endian types, flexible arrays, list heads, and packed layout annotations.
- The exported prototypes depend on `struct ice_sq_cd`, `struct ice_prot_lkup_ext`, and other ICE types available through included ICE headers.

## Integration Points

- `ice_ddp.c` consumes all package layout structures.
- Switch and flow classification code consume field-vector list entries and profile bitmaps.
- Runtime update code uses package buffer allocation and section reservation helpers to construct update package commands.
- Tx scheduler topology code uses `ICE_SID_TX_5_LAYER_TOPO` and runtime config segment definitions.

## Risks

- The structs mirror firmware package binary layout; padding, endian, or flexible-array misuse can break package parsing.
- Section ID constants must match package producer and firmware expectations.
- `ICE_MAX_ENTRIES_IN_BUF()` depends on header and entry sizes; incorrect use can overestimate safe entries.
- Exposed builder APIs require callers to fill section contents in little-endian form.

## Test and Build Signals

- Build failures usually indicate mismatched struct declarations or missing ICE type dependencies.
- Runtime validation is indirect through successful DDP package load, package update commands, field-vector enumeration, and Tx topology section parsing.
- Binary-format tests should validate offsets, section limits, and struct sizes against known DDP package fixtures.
