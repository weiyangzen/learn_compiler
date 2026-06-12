# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/rss.h

## Purpose

This header exposes the ICE VF virtchnl RSS handler interface to the rest of the ICE virtualization code. It keeps RSS implementation details in `rss.c` while allowing `virtchnl.c` to dispatch VF mailbox opcodes to RSS-specific routines.

## Important APIs/Data Structures

- Forward declaration: `struct ice_vf`.
- Handler prototypes: `ice_vc_handle_rss_cfg()`, `ice_vc_config_rss_key()`, `ice_vc_config_rss_lut()`, `ice_vc_config_rss_hfunc()`, `ice_vc_get_rss_hashcfg()`, and `ice_vc_set_rss_hashcfg()`.
- The `add` boolean in `ice_vc_handle_rss_cfg()` selects add versus delete behavior for advanced RSS rules.

## Control Flow

The header has no executable control flow. It declares the functions that `virtchnl.c` binds into the `ice_virtchnl_ops` tables and later invokes from `ice_vc_process_vf_msg()` for RSS-related opcodes.

## Dependencies

The header includes only `<linux/types.h>` for fixed-width integer types and relies on the opaque `struct ice_vf` declaration to avoid pulling the full VF/PF definitions into every includer.

## Integration Points

`virtchnl.c` includes this header and wires the prototypes to `config_rss_key`, `config_rss_lut`, `config_rss_hfunc`, `get_rss_hashcfg`, `set_rss_hashcfg`, and `handle_rss_cfg_msg` operations. The concrete definitions live in `rss.c`.

## Risks

The prototypes take raw `u8 *msg` buffers, so type safety depends on virtchnl message validation before dispatch. Any signature change must be mirrored in `struct ice_virtchnl_ops` from `virtchnl.h` and the definitions in `rss.c`.

## Test/Build Signals

Compile coverage comes from building ICE virtchnl support. Missing or mismatched declarations should surface as compiler errors in `virtchnl.c` or `rss.c`; behavioral testing belongs to the RSS handlers themselves.
