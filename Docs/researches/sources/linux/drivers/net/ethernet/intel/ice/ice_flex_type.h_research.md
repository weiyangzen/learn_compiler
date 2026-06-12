# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_flex_type.h

## Purpose

`ice_flex_type.h` defines the shared data model for ICE flexible-pipeline programming. It names key PTYPE values, tunnel types, profile table layouts, packet-type group state, VSI group state, TCAM/profile mapping structures, profile masks, change-list entries, profile categories, and metadata-init records.

## Important APIs and Data Structures

PTYPE constants cover common L2/L3/L4 packet types plus ESP, AH, NAT-T ESP, GTP-U, PFCP, and L2TPv3 variants. `enum ice_ptype_attrib_type`, `struct ice_ptype_attrib_info`, and `struct ice_ptype_attributes` describe metadata flag refinements for GTP session, extension-header, uplink, and downlink matching.

Tunnel configuration is represented by `enum ice_tunnel_type`, `struct ice_tunnel_entry`, `struct ice_tunnel_table`, `struct ice_dvm_entry`, and `struct ice_dvm_table`.

Package and extraction-sequence state is represented by `struct ice_pkg_es` and `struct ice_es`. `struct ice_es` stores section ID, profile count, field-vector width, refcounts, mask enables, profile map list, field-vector table, RSS symmetry flags, and synchronization primitives.

PTG and VSIG state use `struct ice_ptg_entry`, `struct ice_ptg_ptype`, `struct ice_xlt1`, `struct ice_vsig_prof`, `struct ice_vsig_entry`, `struct ice_vsig_vsi`, and `struct ice_xlt2`. These structures mirror the XLT1 and XLT2 hardware tables used by `ice_flex_pipe.c`.

Profile and TCAM state uses `struct ice_prof_map`, `struct ice_tcam_inf`, `struct ice_prof_id_key`, `struct ice_prof_tcam_entry`, `struct ice_prof_tcam`, `struct ice_prof_redir`, `struct ice_mask`, `struct ice_masks`, `struct ice_prof_id`, and `struct ice_blk_info`.

`enum ice_chg_type` and `struct ice_chs_chg` provide the in-memory change records that `ice_flex_pipe.c` turns into package update sections.

## Control Flow

This header has no executable control flow, but it establishes the state transitions used by `ice_flex_pipe.c`: PTYPEs move among PTGs, VSIs move among VSIGs, VSIGs carry ordered profile lists, profile maps bind caller cookies to hardware profile IDs, and change records are accumulated before being serialized into package buffers.

`struct ice_blk_info` is the central aggregate. Initialization allocates its substructures, package fill populates table mirrors, flow add/remove mutates profile/PTG/VSIG/TCAM members, and teardown releases or zeroes the arrays.

## Dependencies

The header includes `ice_ddp.h` for DDP package structures such as `struct ice_fv_word` and `struct ice_boost_tcam_entry`. It also depends on kernel list, mutex, bitmap, endian, and bit macro types made available through included ICE/kernel headers.

## Integration Points

`ice_flex_pipe.c` is the primary consumer and mutator of nearly every structure in this header.

`ice_flow.h` consumes `enum ice_prof_type`, `ICE_FLOW_PTYPE_MAX`, `enum ice_tunnel_type`, GTP attribute definitions, and profile structures through `ice_flex_pipe.h`.

Package initialization, tunnel setup, RSS, and Flow Director paths all share this state through `struct ice_hw`.

## Risks

Many constants encode hardware table sizes and bit layouts: `ICE_XLT1_CNT`, `ICE_MAX_PTGS`, `ICE_XLT2_CNT`, `ICE_MAX_VSIGS`, `ICE_TCAM_KEY_VAL_SZ`, `ICE_TCAM_KEY_SZ`, and VSIG bit packing macros. Incorrect changes can corrupt table indexing or TCAM key generation.

Several arrays have fixed maximums, including `ICE_MAX_TCAM_PER_PROFILE`, `ICE_MAX_PTG_PER_PROFILE`, `ICE_TUNNEL_MAX_ENTRIES`, and `ICE_DVM_MAX_ENTRIES`. Code that builds profiles must detect exhaustion before writing past these limits.

Endian annotations on package-facing structures are significant. Host-order writes to `__le16` or `__le32` fields would produce invalid package updates.

Metadata flag positions for GTP and VLAN mode are hardware/package contracts and should not be changed without package validation.

## Test and Build Signals

Build failures in `ice_flex_pipe.c` and `ice_flow.c` are the first signal of incompatible structure or enum changes.

Runtime validation should exercise profile add/remove, GTP attribute matching, tunnel port programming, DVM enablement, and package table fill to confirm constants and layouts match loaded package contents.

Static analysis should focus on fixed-size arrays, bit shifts, endian conversions, and list lifetime in `struct ice_blk_info` substructures.
