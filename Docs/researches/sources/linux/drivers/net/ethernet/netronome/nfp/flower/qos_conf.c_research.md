# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/qos_conf.c

## Purpose
This file implements Flower QoS offload for VF rate limiting and TC police action meters. It validates police actions, sends QoS add/delete/stat control messages to firmware, keeps delayed stats caches, and exposes both matchall rate-limit offload and standalone TC action offload.

## Important APIs/Data Structures
- Firmware messages are represented by `struct nfp_police_cfg_head`, `struct nfp_police_config`, and `struct nfp_police_stats_reply`.
- `enum NFP_FL_QOS_TYPES` distinguishes BPS and PPS rate-limit entries.
- Public APIs include `nfp_flower_offload_one_police()`, `nfp_flower_setup_qos_offload()`, `nfp_flower_stats_rlim_reply()`, `nfp_flower_qos_init()`, `nfp_flower_qos_cleanup()`, `nfp_init_meter_table()`, `nfp_flower_stats_meter_request_all()`, `nfp_setup_tc_act_offload()`, `nfp_flower_setup_meter_entry()`, `nfp_flower_search_meter_entry()`, and `nfp_act_stats_reply()`.
- Per-port QoS state lives in `struct nfp_fl_qos`; action meter state lives in `struct nfp_meter_entry`.

## Control Flow
- Matchall replace validates that the target is a non-shared VF representor, that priority is highest, and that police actions use supported conform/exceed semantics. It then sends one BPS and optionally one PPS limiter message and starts delayed stats polling when the first limiter is installed.
- Matchall destroy clears per-representor QoS state, decrements the active limiter count, cancels polling if none remain, and sends delete messages for supported QoS types.
- Matchall stats computes deltas from cached firmware counters and reports delayed hardware stats to TC.
- The delayed worker periodically requests VF rate limiter stats and meter stats, then reschedules itself.
- TC action replace installs meter entries and sends meter QoS messages; destroy sends a meter delete and removes table state; stats reports packet, byte, and drop deltas.

## Dependencies
- Includes kernel hash/rhashtable/vmalloc/math helpers and TC pkt_cls/pkt_sched definitions.
- Depends on Flower control messages, `main.h`, NFP representor/port state, `flow_action` police fields, and `flow_stats_update()`.
- Uses `nfp_ctrl_tx()` to send QoS control messages and Flower feature flags `NFP_FL_FEATS_VF_RLIM`, `NFP_FL_FEATS_QOS_PPS`, and `NFP_FL_FEATS_QOS_METER`.

## Integration Points
- Called from `offload.c` for `TC_SETUP_CLSMATCHALL` and no-device `TC_SETUP_ACT`.
- Stats replies arrive through Flower control-message handling and are demultiplexed between VF rate limiters and action meters by `NFP_FL_QOS_METER`.
- The shared `qos_rate_limiters` count controls whether the delayed stats worker is active for both port QoS and meters.

## Risks
- The same delayed worker services VF limiters and meters; incorrect `qos_rate_limiters` accounting can stop stats polling while one class still exists.
- Rate and burst values are narrowed into 32-bit firmware fields; large TC values need careful validation by callers or firmware.
- Some install loops continue after unsupported zero-rate actions but report success if any action was added, so partial action handling must be understood.
- Delete paths assume firmware safely ignores deletion of a QoS type that was not explicitly configured.
- Meter table access is protected by `meter_stats_lock`, while VF stats use `qos_stats_lock`; mixing these paths without the right lock risks stale or inconsistent stats.

## Test/Build Signals
- Build signals include successful linkage with Flower offload callbacks and rhashtable meter table initialization.
- Runtime signals include TC matchall replace/destroy/stats on VF representors and TC police action replace/destroy/stats.
- Expected extack failures cover non-representor ports, shared blocks, non-VF ports, unsupported PPS, wrong priority, unsupported police conform/exceed actions, peakrate/avrate/overhead, and missing QoS entries.
