# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/health.c

## Purpose
This file implements devlink health reporting for the ice driver. It translates firmware health status events into user-facing devlink reports, reports malicious driver detection events, captures Tx hang diagnostics, and manages health reporter lifecycle.

## Important APIs/Data Structures
- `struct ice_health_status` maps firmware health status codes to descriptions, suggested solutions, and labels for two optional data fields.
- `ice_health_status_lookup[]` is the sorted table searched by `bsearch()` for known health codes.
- `struct ice_mdd_event` is the report payload for MDD events.
- `struct ice_tx_hang_event` is the report payload for Tx hangs and includes ring state, queue indices, interrupt data, descriptor data, and skb dump data.
- Devlink reporter ops are generated for `mdd`, `tx_hang`, `fw`, and `port` reporters.

## Control Flow
- Firmware health events enter through `ice_process_health_status_event()`, which validates element count against the event buffer length, looks up each code, stores the latest FW or port status in `pf->health_reporters`, and calls `devlink_health_report()`.
- Diagnose and dump callbacks for FW and port reporters format the stored status with `ice_describe_status_code()`.
- `ice_report_mdd_event()` creates a stack event and reports it through the MDD reporter.
- `ice_prep_tx_hang_report()` stores non-sleeping-context Tx hang details in the preallocated PF buffer; `ice_report_tx_hang()` later builds a full event and reports it.
- `ice_health_init()` creates mandatory MDD and Tx hang reporters, then creates FW and port reporters only when firmware health reporting is supported and enables FW event delivery.
- `ice_health_deinit()` destroys reporters and disables FW health events when supported.
- `ice_health_clear()` marks MDD and Tx hang reporters healthy after reset.

## Dependencies
This file depends on `ice.h` for PF/ring structures, `ice_adminq_cmd.h` for health status codes and event layouts, and devlink health/fmsg APIs. It also relies on firmware AdminQ support via `ice_aq_set_health_status_cfg()` and feature detection through `ice_is_fw_health_report_supported()`.

## Integration Points
The health data is stored in `struct ice_health` inside `struct ice_pf`, declared by `health.h`. Firmware event processing code should call `ice_process_health_status_event()` for health status events. Tx timeout and MDD paths feed `ice_prep_tx_hang_report()`, `ice_report_tx_hang()`, and `ice_report_mdd_event()`.

## Risks
- `ice_health_status_lookup[]` must remain sorted by code because lookup uses `bsearch()`.
- Unknown firmware health codes are intentionally debug-only, so user-visible diagnostics may omit newer internal firmware syndromes.
- Tx hang dumps dereference `tx_ring`, `tx_buf`, `q_vector`, descriptors, and skb data; callers must prepare valid ring state and avoid lifetime races.
- Reporter creation failures are tolerated by storing NULL, so callers must handle missing reporters.

## Test/Build Signals
Build signals include successful compilation against devlink health APIs and AdminQ health structures. Runtime signals include visible `mdd`, `tx_hang`, `fw`, and `port` health reporters when supported, formatted syndrome/description/solution fields in `devlink health diagnose/show`, MDD event dumps, Tx hang dumps with descriptor/skb payloads, and FW health event enable/disable messages without AdminQ errors.
