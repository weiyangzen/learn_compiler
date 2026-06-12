# Research: sources/linux/drivers/gpu/drm/display/drm_dp_mst_topology.c

## Purpose
This file implements the DRM DisplayPort Multi-Stream Transport topology helper. It owns MST sideband message encoding/decoding, branch and port discovery, topology lifetime management, payload/time-slot allocation, hotplug IRQ processing, remote AUX/I2C operations, DSC AUX selection, and the MST atomic private-object state used by DRM drivers. The implementation is both a protocol engine for DisplayPort sideband messages and a DRM integration layer for connector hotplug, EDID/DDC, and shared MST bandwidth validation.

## Important APIs/Data Structures
- `struct drm_dp_pending_up_req` queues parsed UP requests until `drm_dp_mst_up_req_work()` can process them outside the HPD IRQ path.
- Sideband protocol helpers include `drm_dp_encode_sideband_req()`, `drm_dp_decode_sideband_req()`, `drm_dp_dump_sideband_msg_req_body()`, header/data CRC helpers, request builders, reply parsers, and TX/RX queue helpers.
- Topology lifetime centers on `struct drm_dp_mst_branch` and `struct drm_dp_mst_port`, each using separate topology and malloc krefs. Topology refs keep the live tree stable, while malloc refs keep detached objects available for payload teardown and driver-owned connector state. Public port malloc APIs are `drm_dp_mst_get_port_malloc()` and `drm_dp_mst_put_port_malloc()`.
- Driver-facing topology APIs include `drm_dp_read_mst_cap()`, `drm_dp_mst_topology_mgr_init()`, `drm_dp_mst_topology_mgr_destroy()`, `drm_dp_mst_topology_mgr_set_mst()`, `drm_dp_mst_topology_queue_probe()`, suspend/resume helpers, HPD IRQ helpers, connector AUX registration helpers, detection, EDID reads, and port ancestry checks.
- Payload and atomic APIs include `drm_dp_atomic_find_time_slots()`, `drm_dp_atomic_release_time_slots()`, `drm_dp_add_payload_part1()`, `drm_dp_add_payload_part2()`, `drm_dp_remove_payload_part1()`, `drm_dp_remove_payload_part2()`, `drm_dp_mst_atomic_setup_commit()`, `drm_dp_mst_atomic_wait_for_dependencies()`, `drm_dp_mst_atomic_check_mgr()`, `drm_dp_mst_atomic_check()`, and MST topology state getters.
- DSC helpers include `drm_dp_mst_add_affected_dsc_crtcs()`, `drm_dp_mst_atomic_enable_dsc()`, `drm_dp_mst_aux_for_parent()`, and `drm_dp_mst_dsc_aux_for_port()`.
- `struct drm_dp_mst_topology_state` and `struct drm_dp_mst_atomic_payload` are manipulated as DRM private object state: payload entries track port, PBN, time slots, VCPI, start slot, allocation status, delete state, and DSC enablement.

## Control Flow
MST enablement starts in `drm_dp_mst_topology_mgr_set_mst(true)`: the manager reads DPCD caps, creates the primary branch at LCT 1, writes `DP_MSTM_CTRL` with MST, UP request, and source bits, clears local payload state, and queues topology probe work. `drm_dp_mst_link_probe_work()` sends `CLEAR_PAYLOAD_ID_TABLE` when needed, then recursively issues `LINK_ADDRESS` messages through `drm_dp_check_and_send_link_address()`.

Sideband down requests are built into `drm_dp_sideband_msg_tx`, queued by `drm_dp_queue_down_tx()`, chunked by `process_single_tx_qlock()`, written through DPCD sideband registers in chunks capped by both the manager transaction size and the 16-byte sideband transfer limit, and completed by `drm_dp_mst_handle_down_rep()` after HPD IRQ processing reads and parses the reply. `drm_dp_mst_wait_tx_reply()` waits up to four seconds, optionally polling HPD IRQs in 50 ms intervals when the driver provides `poll_hpd_irq`.

UP requests flow through `drm_dp_mst_hpd_irq_handle_event()`, `drm_dp_mst_handle_up_req()`, ACK generation, `up_req_list`, and `drm_dp_mst_up_req_work()`. Connection-status notifications can update ports, create connectors, change peer device type, register or unregister I2C-over-sideband adapters, recurse into downstream MST branches, and trigger hotplug events. Resource-status notifications are parsed and logged, but this file explicitly notes that a handler is still missing.

Atomic modesetting first records payload requirements with `drm_dp_atomic_find_time_slots()` or release intent with `drm_dp_atomic_release_time_slots()`. `drm_dp_mst_atomic_check_mgr()` validates downstream branch/port PBN limits, total time slots, payload count, and VCPI assignment. Commit-time helpers then program local DFP payload table entries, generate ACT through the driver, send remote `ALLOCATE_PAYLOAD` sideband messages, and finally compact state when payloads are removed.

Remote access flows through fake AUX and I2C adapters hanging off MST ports. DPCD reads/writes become `REMOTE_DPCD_READ` and `REMOTE_DPCD_WRITE` sideband requests, while DDC transactions are accepted only if they match the supported remote-I2C read or write shapes before being serialized into `REMOTE_I2C_READ` or `REMOTE_I2C_WRITE`.

## Dependencies
- Linux core headers for bitfields, delays, errno, export, I2C, kernel helpers, random bytes, scheduling, seq output, krefs, workqueues, wait queues, and optional stack-depot based ref history.
- DRM headers for DP helpers, MST helper types, atomic state/private objects, EDID, fixed-point arithmetic, debug printing, connector hotplug, and probe helpers.
- Local headers `drm_dp_helper_internal.h` and `drm_dp_mst_topology_internal.h`.
- Hardware-facing operations are DPCD AUX transfers, remote AUX/I2C transactions, payload table writes, and sideband message registers defined by DisplayPort constants.

## Integration Points
- DRM drivers instantiate `struct drm_dp_mst_topology_mgr`, provide callbacks such as `add_connector` and optional `poll_hpd_irq`, and call the HPD, suspend/resume, detect, EDID, atomic, and payload part helpers from their connector/encoder/atomic paths.
- Connector creation is delegated through `mgr->cbs->add_connector()`, followed by `drm_connector_dynamic_register()` and delayed connector destruction through a dedicated ordered workqueue.
- Remote sink access is exposed as a fake remote `drm_dp_aux` with `drm_dp_mst_dpcd_read()` and `drm_dp_mst_dpcd_write()`, plus an I2C adapter implementing I2C-over-sideband for EDID/DDC.
- Atomic MST topology state is attached to DRM atomic transactions as a private object, so normal DRM atomic validation and commit dependency ordering can coordinate shared MST resources across connectors.
- DSC integration chooses between endpoint AUX, upstream virtual DPCD AUX, parent AUX, or root AUX depending on FEC support, virtual DPCD topology, and device quirks.
- Debug integration includes `drm_dp_mst_dump_topology()`, sideband message dumping, payload table reads, DPCD dumps, and optional topology reference history under `CONFIG_DRM_DEBUG_DP_MST_TOPOLOGY_REFS`.

## Risks
- Lifetime correctness is delicate because topology krefs and malloc krefs intentionally diverge. A missing get/put can either leak disconnected branches/ports or free a port still needed for payload teardown.
- Sideband parsing and chunking depend on strict DisplayPort length, CRC, sequence, and request-type matching. Malformed replies, lost HPD pulses, or out-of-order chunks can cause timeouts or protocol errors.
- Locking spans `mgr->lock`, `mgr->qlock`, `mgr->probe_lock`, `mgr->up_req_lock`, `mgr->delayed_destroy_lock`, and DRM modeset locks. Connector destruction is deferred specifically to avoid lock-order problems.
- Topology updates race with userspace-visible connectors and atomic commits. The code validates stale port pointers before use, but callers must still follow the documented MST helper call ordering.
- Hardware quirks are visible in GUID repair, payload table clearing, HPD polling, virtual DPCD/DSC routing, and Synaptics DSC handling, so apparently simple changes can regress real hubs.
- The UP `RESOURCE_STATUS_NOTIFY` path is parsed but not fully handled, which is an explicit behavioral gap for dynamic resource updates.
- Remote I2C and DPCD helpers depend on replies reporting the expected byte counts. Short or malformed replies return protocol or IO errors and can affect EDID discovery for downstream connectors.

## Test/Build Signals
- `drm_dp_encode_sideband_req()`, `drm_dp_decode_sideband_req()`, and `drm_dp_dump_sideband_msg_req_body()` are exported with `EXPORT_SYMBOL_FOR_TESTS_ONLY`, indicating KUnit/selftest coverage for sideband protocol serialization.
- Optional `CONFIG_DRM_DEBUG_DP_MST_TOPOLOGY_REFS` adds stack-history tracking for topology references and helps diagnose lifetime bugs.
- Runtime debug signals include DRM DP/KMS logs, sideband TX dumps on timeout or send failure, topology/payload/DPCD dumps through `drm_dp_mst_dump_topology()`, and warning checks for invalid atomic payload operations.
- Build correctness depends on the public MST helper structs and constants from DRM DP headers matching this implementation's private state, sideband body layouts, and payload state transitions.
