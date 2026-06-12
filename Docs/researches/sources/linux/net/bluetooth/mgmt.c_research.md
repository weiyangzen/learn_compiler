# Research: sources/linux/net/bluetooth/mgmt.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_53da7ce94953_0001: lines 1-10238
- chunk_b0e3a035b2df_0002: lines 10239-10636

## Synthesized Findings

### chunk_53da7ce94953_0001 lines 1-10238

# Chunk Research: chunk_53da7ce94953_0001

Source path: `sources/linux/net/bluetooth/mgmt.c`
Line range: 1-10238

## Scope

This chunk covers the beginning and majority of the Linux Bluetooth management socket implementation. It defines the management protocol version/revision, advertised command/event opcode tables, HCI-to-management status conversion, most management command handlers, the handler dispatch table, and many exported event helpers used by HCI, SMP, advertising, discovery, and power-management code. The range ends inside `is_filter_match()`, after UUID-based EIR filtering but before the duplicate-filter restart logic and the remaining device-found/discovery/channel registration tail.

## APIs And Entry Points

- Public constants and command/event tables: `MGMT_VERSION`, `MGMT_REVISION`, `mgmt_commands`, `mgmt_events`, plus reduced untrusted command/event tables.
- Public helpers exported from this chunk include `mgmt_fill_version_info()`, `mgmt_get_adv_discov_flags()`, `mgmt_get_connectable()`, `mgmt_new_settings()`, `mgmt_phy_configuration_changed()`, index/power callbacks, key-notification callbacks, connection/pairing event callbacks, and local-name/class completion callbacks.
- The central dispatch object is `static const struct hci_mgmt_handler mgmt_handlers[]`, mapping management opcodes to handlers, expected sizes, and flags such as `HCI_MGMT_NO_HDEV`, `HCI_MGMT_UNTRUSTED`, `HCI_MGMT_VAR_LEN`, `HCI_MGMT_UNCONFIGURED`, and `HCI_MGMT_HDEV_OPTIONAL`.
- Read/query handlers include version, commands, regular/unconfigured/extended index lists, controller info, extended info, configuration info, PHY configuration, controller capabilities, experimental features, device flags, advertising features/size, advertising monitor features, local OOB data, connection info, clock info, mesh features, connections, and default system/runtime config handlers delegated to `mgmt_config.h`.
- Configuration command handlers include powered, discoverable, connectable, fast connectable, bondable, link security, SSP, LE, BR/EDR, local name, device class, appearance, static/public address, external config, scan params, secure connections, debug keys, privacy, wideband speech, blocked keys, default PHY, default config, device flags, mesh receiver, and raw synchronous HCI command passthrough.
- Device/security lifecycle handlers include link key/LTK/IRK loading, remote OOB add/remove, pairing/cancel/unpair, disconnect, PIN/user-confirm/passkey replies, block/unblock, add/remove device, and LE connection parameter loading.
- Advertising and monitoring handlers include legacy `set_advertising`, multi-instance add/remove, extended advertising params/data split flow, advertising size/features queries, advertising monitor add/remove with optional RSSI thresholds, and mesh advertising send/cancel.

## Control Flow

Management commands follow a repeated pattern: validate payload length or enum values, check controller capabilities and flags, lock `hdev` where shared state is touched, reject conflicting pending commands, mutate `hdev` state or lists, and respond synchronously or queue asynchronous HCI work.

Asynchronous command execution uses `mgmt_pending_add()` or `mgmt_pending_new()` to retain the socket, opcode, parameter buffer, and optional callback/user data. HCI work is usually submitted with `hci_cmd_sync_queue()` when the controller must be running, or `hci_cmd_sync_submit()` for operations allowed during setup/power transitions. Completion callbacks validate the pending command with `mgmt_pending_valid()` or `mgmt_pending_listed()`, send `mgmt_cmd_complete()` or `mgmt_cmd_status()`, emit follow-up events such as `MGMT_EV_NEW_SETTINGS`, then free/remove the pending command.

Power and settings control is split across direct handlers and controller lifecycle callbacks. `set_powered()` queues `set_powered_sync()`, while `mgmt_power_on()`, `__mgmt_power_off()`, and `mgmt_set_powered_failed()` reconcile pending commands, restart LE background actions, send settings events, and complete or fail outstanding operations. Related setters often support a powered-off fast path that only flips host-side flags and emits settings without HCI traffic.

Discovery flow uses `start_discovery_internal()` and `start_service_discovery()` to validate discovery type, clear prior filters, populate `hdev->discovery` fields, enqueue `hci_start_discovery_sync()`, and transition through `DISCOVERY_STARTING` to `DISCOVERY_FINDING`. `stop_discovery()` verifies the active type, queues `hci_stop_discovery_sync()`, and moves through `DISCOVERY_STOPPING` to `DISCOVERY_STOPPED`. The chunk begins the result-filtering side with `eir_has_uuids()` and `is_filter_match()`.

Advertising flow distinguishes the global Set Advertising mode from instance-based advertising. Set Advertising toggles flags and possibly starts/stops instance 0. Add Advertising creates or updates `adv_info`, validates managed TLV data, emits added events for new instances, and schedules the chosen instance when powered. Extended advertising separates parameter registration from data upload, removing pending/new instances on failure.

Pairing flow attaches management pending commands to `hci_conn` callbacks. `pair_device()` creates or reuses BR/EDR or LE connections, records `cmd->user_data = hci_conn_get(conn)`, installs connect/security/disconnect confirmation callbacks, and completes through `pairing_complete()` or SMP completion. User pairing responses route either to SMP helpers for LE or HCI commands for BR/EDR.

## State And Data Effects

- `hdev` flags are the main state surface: power, connectable, discoverable, bondable, BR/EDR, LE, SSP, secure connections, debug keys, privacy, advertising, fast connectable, wideband speech, mesh, experimental feature flags, RPA state, and configuration/unconfigured state.
- `hdev->mgmt_pending` tracks in-flight commands and is guarded by `hdev->mgmt_pending_lock` for sync-worker checks. Many user-visible busy responses are based on pending operations that would race over the same HCI state.
- Timed work is initialized in `mgmt_init_hdev()` for discoverable timeout, service-cache refresh, RPA expiry, and mesh send completion. Index removal cancels these delayed works.
- Persistent or semi-persistent controller data is updated in lists and caches: UUID list, link keys, LTKs, IRKs, blocked keys, accept/reject lists, LE connection parameters, remote OOB data, advertising instances, advertising monitors, and mesh transmit handles.
- Discovery state includes type, RSSI threshold, UUID filters, limited mode, result filtering, invalid RSSI reporting, paused state, and discovery state machine values.
- Socket subscription behavior changes after some reads: extended index reads switch sockets to extended index events; extended info reads switch from local-name/class events to extended-info events; OOB and experimental-feature reads enable their corresponding event classes.
- Event emission uses `mgmt_send_event()`/`mgmt_send_event_skb()` wrappers with trusted-only or limited socket flags and optional skip sockets so command initiators do not receive duplicate notifications.

## Dependencies

- Public Bluetooth management ABI definitions come from `<net/bluetooth/mgmt.h>`, with HCI device/connection primitives from `<net/bluetooth/hci_core.h>`, socket helpers from `<net/bluetooth/hci_sock.h>`, and L2CAP/SMP integration from `<net/bluetooth/l2cap.h>` and `"smp.h"`.
- Management utility/config helpers come from `"mgmt_util.h"` and `"mgmt_config.h"`, including pending-command helpers, command/event sending, and default system/runtime config handlers.
- Advertising data parsing/building depends on `"eir.h"` helpers for EIR/TLV append and name length calculations.
- Vendor/extension paths depend on `"msft.h"` and `"aosp.h"` for advertising monitor support, quality reports, and controller capability reporting.
- Most hardware effects are delegated to HCI core sync helpers: `hci_set_powered_sync`, scan/connectable/discoverable updates, LE host support writes, advertising setup/update/scheduling/removal, clock/connection-info reads, local OOB reads, passive scan updates, link aborts, and connection parameter updates.
- SMP functions handle LE OOB generation, pairing cancellation/removal, user confirmation replies, and key storage interactions.

## Risks And Invariants

- Locking discipline is critical. Most `hdev` mutable state is read or written under `hci_dev_lock(hdev)`, while sync workers separately verify pending commands under `hdev->mgmt_pending_lock`. The visible comment in `set_device_flags()` notes a possible early-lock concern around `hdev->conn_flags`.
- Pending-command lifetime is delicate because async completions may race with cancellation, power-off, or index removal. Completion functions usually guard with `-ECANCELED`, `mgmt_pending_valid()`, or `mgmt_pending_listed()` before dereferencing command state.
- Variable-length command parsing must preserve overflow guards. Several handlers compute maximum counts from `U16_MAX`, compare expected lengths with `struct_size()`, and reject mismatches before walking arrays.
- State is sometimes intentionally changed before HCI completion so later data generation observes the requested target state. Error paths must restore flags where needed, such as SSP, BR/EDR, advertising instances, or secure connection state.
- Powered-off behavior is not uniform: some commands are rejected, some only change stored host policy, and some are allowed during configuration. Changing this matrix can break userspace expectations.
- Address-type conversion is central. Management address types are converted to HCI LE address types by `le_addr_type()` and back by `link_to_bdaddr()`; wrong conversions affect pairing, key storage, connection lookup, and event identity.
- Advertising TLV validation rejects user-provided fields that are managed by flags. This protects EIR uniqueness and reserved space calculations; weakening it can produce malformed advertising data.
- Key-loading paths intentionally skip blocked or invalid keys rather than failing the whole command in some cases. This behavior is part of persistence compatibility.
- Experimental feature setters mix global no-controller features and per-controller features; index validation must stay aligned with each feature UUID.

## Unresolved Cross-Chunk References

- The chunk ends inside `is_filter_match()`. The remaining RSSI duplicate-filter restart logic, advertising-monitor device-found/lost handling, mesh/device-found reporting, remote-name/discovering/suspend/resume events, channel registration, init/exit, and cleanup functions are outside this line range.
- `mgmt_send_event()`, `mgmt_send_event_skb()`, `mgmt_cmd_complete()`, pending-command list helpers, and management-channel dispatch internals are declared elsewhere and are only consumed here.
- Several handlers referenced in `mgmt_handlers[]` come from `mgmt_config.h` rather than this source chunk: default system/runtime config read/write operations.
- The exact HCI sync helper semantics, workqueue ordering, and flag definitions live in HCI core files and headers outside this chunk.
- SMP pairing and key-store semantics are delegated to SMP code outside this range; this chunk only shows the management-facing callbacks and command routing.
- Advertising monitor backends depend on Microsoft extension support and HCI monitor helpers outside this file.


### chunk_b0e3a035b2df_0002 lines 10239-10636

# Chunk Research: chunk_b0e3a035b2df_0002

Source path: `sources/linux/net/bluetooth/mgmt.c`
Line range: 10239-10636

## Scope

This chunk is the final section of `mgmt.c`. It covers the tail of discovery-result filtering, management event emission for advertisement monitor device found/lost notifications, mesh-specific LE device-found reporting, generic device-found and remote-name reporting, controller discovery/suspend/resume events, management channel registration/unregistration, and per-socket mesh cleanup.

The range starts inside `is_filter_match()` and ends at the end of `mgmt_cleanup()`. Earlier helper definitions, command handlers, pending-command machinery, mesh send internals, and index/power lifecycle handlers are outside this chunk but are directly referenced by functions in this range.

## APIs And Data Defined

- `mgmt_adv_monitor_device_lost(struct hci_dev *hdev, u16 handle, bdaddr_t *bdaddr, u8 addr_type)`: exported Bluetooth management event helper. It builds `struct mgmt_ev_adv_monitor_device_lost`, stores the monitor handle in little endian, copies the address, stores the supplied address type unchanged, and emits `MGMT_EV_ADV_MONITOR_DEVICE_LOST`.
- `mgmt_send_adv_monitor_device_found(...)`: private helper that converts an already-built `MGMT_EV_DEVICE_FOUND` skb into an `MGMT_EV_ADV_MONITOR_DEVICE_FOUND` skb by prefixing a little-endian monitor handle and copying the original device-found payload.
- `mgmt_adv_monitor_device_found(...)`: private routing helper for LE advertising reports when active discovery, passive scanning, or advertisement monitoring is involved.
- `mesh_device_found(...)`: private mesh-specific LE advertisement event builder. It optionally filters advertising and scan-response data by `hdev->mesh_ad_types`, then emits `MGMT_EV_MESH_DEVICE_FOUND`.
- `mgmt_device_found(...)`: exported Bluetooth management event helper for BR/EDR and LE discovery reports. It applies active/passive discovery and advertisement-monitor gating, discovery filters, limited-discovery filters, event skb construction, optional Class-of-Device EIR insertion, and advertisement monitor fanout.
- `mgmt_remote_name(...)`: exported helper that reports a remote name result as `MGMT_EV_DEVICE_FOUND`, using `EIR_NAME_COMPLETE` when a name is available or `MGMT_DEV_FOUND_NAME_REQUEST_FAILED` when it is not.
- `mgmt_discovering(struct hci_dev *hdev, u8 discovering)`: exported helper that emits `MGMT_EV_DISCOVERING` with `hdev->discovery.type`.
- `mgmt_suspending(struct hci_dev *hdev, u8 state)`: exported helper that emits `MGMT_EV_CONTROLLER_SUSPEND`.
- `mgmt_resuming(struct hci_dev *hdev, u8 reason, bdaddr_t *bdaddr, u8 addr_type)`: exported helper that emits `MGMT_EV_CONTROLLER_RESUME`, including a wake address when supplied or a zeroed address otherwise.
- `static struct hci_mgmt_chan chan`: registers the control management channel using `HCI_CHANNEL_CONTROL`, `mgmt_handlers`, `ARRAY_SIZE(mgmt_handlers)`, and `mgmt_init_hdev`.
- `mgmt_init()` / `mgmt_exit()`: exported module lifecycle hooks that register and unregister `chan` with the HCI socket management channel layer.
- `mgmt_cleanup(struct sock *sk)`: exported socket cleanup hook that completes and removes queued mesh transmissions associated with the closing socket.

## Control Flow

`is_filter_match()` in this chunk rejects discovery reports below the configured RSSI threshold, rejects invalid RSSI when a threshold exists, and rejects reports whose EIR and scan response both lack one of the UUIDs in `hdev->discovery.uuids`. If `HCI_QUIRK_STRICT_DUPLICATE_FILTER` is set, the threshold is checked again after UUID processing so low-RSSI duplicates can still be handled by the scan-restart logic before final rejection.

Advertisement monitor found handling has three modes. If a normal device-found event should be reported and there are no pending monitor notifications, `mgmt_adv_monitor_device_found()` sends the original skb as `MGMT_EV_DEVICE_FOUND` and returns. Otherwise it clears `hdev->advmon_pend_notify`, walks `hdev->monitored_devices`, sends one monitor-specific found event for each matching address whose `dev->notified` flag is still false, and records whether any monitor is still pending notification. For monitor-only reports, it emits a handle-0 event when the report is for an already-notified matched monitor or when Microsoft monitor offload is not supported. It then either emits or frees the original device-found skb depending on `report_device`.

`mesh_device_found()` first checks whether `hdev->mesh_ad_types` contains any requested AD types. With no requested type, every LE report is accepted. Otherwise it scans both the EIR data and scan response as length-prefixed AD structures and accepts the report when any AD type matches the configured list. Accepted reports allocate an event skb, fill address, RSSI, instant, flags, append EIR and scan-response bytes, set the combined EIR length, and send the skb.

`mgmt_device_found()` is the central entry point for reports from HCI event processing. It first mirrors LE reports to mesh reporting when `HCI_MESH` is set. It then suppresses non-kernel-initiated discovery reports except for passive LE reports in `hdev->pend_le_reports` and reports caused by active advertisement monitoring. Service-discovery filters and limited-discovery filters are applied before allocation. The final skb is populated as `MGMT_EV_DEVICE_FOUND`, with legacy BR/EDR invalid RSSI converted to zero when `report_invalid_rssi` is not requested. If a BR/EDR Class of Device is available and absent from EIR, a generated `EIR_CLASS_OF_DEV` field is appended before scan-response data. Final dispatch goes through advertisement monitor routing instead of directly calling `mgmt_event_skb()`.

The remaining event helpers are straight-line constructors for management events. `mgmt_cleanup()` takes `hci_dev_list_lock` for read, iterates all HCI devices, repeatedly calls `mgmt_mesh_next(hdev, sk)` for the target socket, and completes each matching mesh send silently through `mesh_send_complete(..., true)`.

## State And Data Effects

- Reads discovery state from `hdev->discovery`: RSSI threshold, UUID filter count/list, `result_filtering`, `limited`, `report_invalid_rssi`, and discovery type.
- Reads feature and mode state from `hdev`: `HCI_MESH`, `mesh_ad_types`, `pend_le_reports`, advertisement-monitoring state via `hci_is_adv_monitoring()`, monitor offload support via `msft_monitor_supported()`, and duplicate-filter behavior via `hci_test_quirk()`.
- Mutates advertisement monitor notification state: `hdev->advmon_pend_notify` is recalculated, and matching `struct monitored_device.notified` entries are set true after sending their first monitor-specific found event.
- Allocates and sends skbs through `mgmt_alloc_skb()`, `skb_put()`, `skb_put_data()`, `mgmt_event_skb()`, and `mgmt_event()`. In the monitor-only path, the original device-found skb is consumed with `kfree_skb()`.
- Encodes management ABI fields in little endian using `cpu_to_le16()`, `cpu_to_le32()`, and `cpu_to_le64()`.
- `mgmt_cleanup()` mutates mesh transmit queues indirectly through `mesh_send_complete()`, which removes `struct mgmt_mesh_tx` entries via earlier mesh utility code while suppressing completion events when `silent` is true.
- The static `chan` object is registered into and removed from the HCI management channel registry by `hci_mgmt_chan_register()` and `hci_mgmt_chan_unregister()`.

## Dependencies

- Management ABI types and event IDs are declared in `sources/linux/include/net/bluetooth/mgmt.h`, including `mgmt_ev_device_found`, `mgmt_ev_adv_monitor_device_found`, `mgmt_ev_adv_monitor_device_lost`, `mgmt_ev_mesh_device_found`, `mgmt_ev_discovering`, `mgmt_ev_controller_suspend`, and `mgmt_ev_controller_resume`.
- Public prototypes for the exported helpers in this chunk are in `sources/linux/include/net/bluetooth/hci_core.h` and `sources/linux/include/net/bluetooth/bluetooth.h`.
- `struct monitored_device` and `struct hci_mgmt_chan` are defined in `hci_core.h`; `struct mgmt_mesh_tx` and mesh queue helpers are defined in `net/bluetooth/mgmt_util.h`.
- Event allocation and send helpers come from the earlier local `mgmt.c` wrappers around `mgmt_alloc_skb()`, `mgmt_send_event_skb()`, and `mgmt_send_event()`.
- Discovery parsing depends on earlier local helpers `eir_has_uuids()` and `has_uuid()`, plus EIR helpers/macros such as `eir_get_data()`, `eir_append_data()`, `eir_precalc_len()`, `eir_skb_put_data()`, `EIR_FLAGS`, `EIR_CLASS_OF_DEV`, `EIR_NAME_COMPLETE`, and `LE_AD_LIMITED`.
- Address conversion depends on earlier local `link_to_bdaddr()`, Bluetooth address helpers such as `bacpy()` and `bacmp()`, and link constants `ACL_LINK` and `LE_LINK`.
- Main callers found in this tree include `hci_event.c` for `mgmt_device_found()` and `mgmt_remote_name()`, `hci_core.c` for discovering/suspend/resume events, `msft.c` for advertisement monitor lost events, `hci_sock.c` for socket cleanup, and `af_bluetooth.c` for management init/exit.

## Risks And Invariants

- `mgmt_send_adv_monitor_device_found()` assumes the source skb layout is exactly `struct mgmt_ev_device_found` plus trailing EIR bytes. The length calculation depends on `struct mgmt_ev_adv_monitor_device_found` being that same payload prefixed by `monitor_handle`.
- Ownership of `skb` in `mgmt_adv_monitor_device_found()` is path-sensitive. Early return consumes it through `mgmt_event_skb()`, report-device paths send it once, and monitor-only paths free it after any derived monitor events are emitted. Any new path must preserve single ownership.
- `hdev->advmon_pend_notify` and `dev->notified` are stateful suppression mechanisms. Incorrect updates can cause duplicate monitor found events or missing first-match notifications.
- Mesh AD parsing advances by `eir[i] + 1` and accesses `eir[i + 1]` only while `i + 1 < len`. It does not locally validate that each advertised field length fits fully inside the buffer before advancing; it relies on the caller-provided EIR buffers being well-formed enough for this iteration pattern.
- `mgmt_device_found()` can send a mesh event before later filters suppress the normal device-found event. That is intentional in this chunk but means mesh reporting is not governed by service-discovery or limited-discovery filters.
- The Class-of-Device append path reserves 5 extra bytes and always copies `sizeof(eir_cod)` after `eir_append_data()` updates `eir_len`. This relies on `eir_append_data()` producing the expected 5-byte AD structure for a 3-byte Class of Device.
- `mgmt_cleanup()` holds `hci_dev_list_lock` while removing mesh transmissions through `mesh_send_complete()`. Its safety depends on mesh queue locking/list semantics in `mgmt_util.c` and on `mesh_send_complete(..., true)` not emitting user-visible completion events during socket teardown.
- The `chan` initializer depends on `mgmt_handlers` staying aligned with management opcodes and on `mgmt_init_hdev` being initialized before devices are used through the control channel.

## Unresolved Cross-Chunk References

- Lines before this range contain the beginning of `is_filter_match()`, including its signature and the full RSSI-filter comment, plus the definitions of `eir_has_uuids()` and `has_uuid()`.
- Earlier chunks define the management command handler table `mgmt_handlers`, the command handlers it references, the `mgmt_event()` and `mgmt_event_skb()` wrappers, `mgmt_init_hdev()`, `mesh_send_complete()`, and the mesh send scheduling workflow used by cleanup.
- Earlier lifecycle code such as `mgmt_index_added()`, `mgmt_index_removed()`, `mgmt_power_on()`, and `__mgmt_power_off()` determines when delayed work is initialized/canceled and how pending commands are completed relative to the final registration and cleanup code here.
- Callers in `hci_event.c`, `hci_core.c`, `msft.c`, `hci_sock.c`, and `af_bluetooth.c` determine locking context, buffer validity, and event sequencing for these exported helpers; those call-site guarantees are not visible in this chunk.
- The implementation of `msft_monitor_supported()`, advertisement monitor list maintenance, and monitor lost/found state transitions are outside this chunk, so the exact controller-offload behavior is only inferable from the visible conditions here.

