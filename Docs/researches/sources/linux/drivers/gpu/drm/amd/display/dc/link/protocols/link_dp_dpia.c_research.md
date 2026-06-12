# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.c

## Purpose
`link_dp_dpia.c` handles DP-in-USB4/DPIA tunneling metadata and HPD querying. It reads DPCD tunneling capability registers into `dc_link` capability state, asks DMUB for DPIA HPD state, and converts the stored capability/bandwidth-allocation state into stream tunnel settings.

## Important APIs/Data Structures
The public APIs are `dpcd_get_tunneling_device_data`, `dpia_query_hpd_status`, and `link_decide_dp_tunnel_settings`. The important data structures are `link->dpcd_caps.usb4_dp_tun_info`, `link->dpia_bw_alloc_config`, `struct dc_tunnel_settings`, `struct dc_stream_state`, and DMUB `union dmub_rb_cmd`. Local DPCD address defines cover tunneling capability support, DP-in adapter info, USB4 driver ID, and USB4 router topology ID.

## Control Flow
`dpcd_get_tunneling_device_data` reads three tunneling bytes from DPCD, stores raw capability bits, exits early when DP tunneling is not advertised, optionally reads bandwidth allocation capability/tunnel info, logs adapter/router data, and finally reads the USB4 topology ID array. `dpia_query_hpd_status` builds a `DMUB_CMD__QUERY_HPD_STATE` command for an AUX DPIA instance, updates `link->hpd_status` from the DMUB reply on success, and forces HPD false on failure. `link_decide_dp_tunnel_settings` zeroes the output and, for DP SST/MST streams, enables tunneling and bandwidth allocation fields when the relevant DPCD and driver bits are set.

## Dependencies
The file includes `dc.h`, `inc/core_status.h`, `dpcd_defs.h`, `link_dp_dpia.h`, `link_hwss.h`, `dm_helpers.h`, `dmub/inc/dmub_cmd.h`, `link_dpcd.h`, `link_dp_training.h`, and `dc_dmub_srv.h`. It relies on `core_link_read_dpcd`, `dc_wake_and_execute_dmub_cmd`, DMUB command layouts, and DPCD bitfield definitions.

## Integration Points
Capability detection calls into this file to populate USB4 tunneling fields. IRQ and bandwidth-allocation code later uses those fields to decide whether tunneling status IRQs and USB4 DP bandwidth allocation are meaningful. Stream validation and commit paths consume `dc_tunnel_settings` populated here.

## Risks
The function returns `DC_OK` only when DPCD reads succeed and DP tunneling data is coherent; early exits skip topology and bandwidth data. HPD status depends on DMUB command success and maps failures to disconnected state. `link_decide_dp_tunnel_settings` trusts previously populated fields, so stale or failed capability reads can suppress tunneling or allocation setup.

## Test/Build Signals
Build signals include valid DMUB command structure definitions and DPCD constants. Runtime signals include successful DPCD reads at USB4 tunneling addresses, correct logs for router/adapter IDs, DMUB HPD query success, and tunnel settings showing expected `should_enable_dp_tunneling` and `should_use_dp_bw_allocation` values.
