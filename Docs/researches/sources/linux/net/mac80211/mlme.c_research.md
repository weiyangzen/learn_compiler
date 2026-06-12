# Research: sources/linux/net/mac80211/mlme.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f9154e1c183b_0001: lines 1-8937
- chunk_97a19a0786f0_0002: lines 8938-11325

## Synthesized Findings

### chunk_f9154e1c183b_0001 lines 1-8937

# Chunk Research: chunk_f9154e1c183b_0001

Source: `sources/linux/net/mac80211/mlme.c`
Line range: 1-8937

## Scope

This chunk covers the first 8937 lines of `net/mac80211/mlme.c`, the station/client-side MLME implementation for mac80211. It includes association/authentication setup and retries, channel and capability negotiation, association request construction, CSA handling, power-save and WMM handling, association response processing, beacon/probe/deauth/disassoc receive paths, advertised and negotiated TID-to-link mapping, connection monitoring timers, and the beginning of the PM quiesce function. The chunk ends in the middle of `ieee80211_mgd_quiesce()` under `CONFIG_PM`, so suspend/resume cleanup behavior is only partially visible here.

## Public and Exported APIs in This Chunk

- `ieee80211_sta_reset_beacon_monitor()` and `ieee80211_sta_reset_conn_monitor()` reset station beacon-loss and connection-idle timers unless hardware or driver beacon/connection monitoring owns the job.
- `ieee80211_determine_chan_mode()` is `VISIBLE_IF_MAC80211_KUNIT` and exported for KUnit. It parses AP elements, determines the AP mode and usable channel request, applies regulatory/capability downgrades, validates mandatory rate/membership selectors, and returns parsed elements or an error pointer.
- `ieee80211_calc_chandef_subchan_offset()` and `ieee80211_rearrange_tpe_psd()` are KUnit-visible helpers for subchannel/TPE reshaping.
- `ieee80211_send_pspoll()`, `ieee80211_send_nullfunc()`, and `ieee80211_send_4addr_nullfunc()` build and transmit station control/data-null frames for power-save, connection probing, and 4-address mode notification.
- `ieee80211_chswitch_done()` is exported for drivers to report CSA completion/failure.
- `ieee80211_recalc_ps()`, `ieee80211_recalc_ps_vif()`, dynamic PS work/timer callbacks, `ieee80211_dfs_cac_timer_work()`, `ieee80211_sta_handle_tspec_ac_params()`, and `ieee80211_mgd_set_link_qos_params()` update local/vif power-save and QoS state.
- `ieee80211_beacon_loss()`, `ieee80211_connection_loss()`, and `ieee80211_disconnect()` are exported driver-facing station disconnect/loss notification APIs that queue managed work.
- `ieee80211_get_reason_code_string()` maps selected WLAN reason codes to strings.
- `ieee80211_req_neg_ttlm()`, `ieee80211_process_neg_ttlm_req()`, `ieee80211_process_neg_ttlm_res()`, `ieee80211_process_ttlm_teardown()`, and exported `ieee80211_send_teardown_neg_ttlm()` handle negotiated TID-to-link mapping for MLO.
- `ieee80211_sta_rx_queued_ext()` and `ieee80211_sta_rx_queued_mgmt()` dispatch queued management frames.
- `ieee80211_sta_connection_lost()`, `ieee80211_mgd_conn_tx_status()`, and `ieee80211_sta_work()` are central station state-machine helpers for loss handling, TX-status feedback, auth/assoc retries, and active AP probing.

## Major Control Flow

### Timer and retry foundation

The file starts with auth/assoc timeout constants, retry limits, TTLM timing constants, and module parameters for nullfunc/probe retries, beacon-loss count, and probe wait time. `run_again()` is the shared timeout scheduler for `sdata->u.mgd.timer`: it only moves the timer earlier, so callers must reschedule their next pending timeout after each timer firing. This drives authentication retry, association retry, SAE continuation waits, assoc comeback waits, and AP probe timeouts.

Beacon and connection monitor timers are separate from the main managed timer. Beacon monitor expiry queues beacon/connection-loss work. Connection monitor expiry checks per-link last ACK/RX time and either reschedules to the latest active link timeout or queues monitor work to probe the AP.

### Channel, mode, and capability negotiation

`ieee80211_determine_ap_chan()` derives the AP connection mode and `cfg80211_chan_def` from parsed elements. It handles special S1G and 6 GHz cases first, then progresses legacy -> HT -> VHT -> HE -> EHT -> UHR. It validates HT primary channel, VHT/HE/EHT/UHR chandef compatibility, 6 GHz HE/EHT requirements, EHT puncturing, and UHR NPCA disabled subchannel bitmap constraints.

`ieee80211_determine_chan_mode()` loops until the parser and negotiated connection mode agree. It then validates AP-required rates/membership selectors against userspace selectors plus locally supported HT/VHT/HE/EHT/UHR selectors, applies regulatory/channel usability downgrades, and checks mandatory HT/VHT/HE/EHT MCS/NSS support. The mode only decreases, so the retry loop is intended to terminate.

`ieee80211_config_bw()` is used after association and on beacon/ML reconfig updates. It re-runs AP channel derivation, rejects AP mode changes, updates HT operation mode, downgrades AP bandwidth to the connection's negotiated bandwidth limit, rearranges 6 GHz TPE data for the used channel, and applies a changed channel request through `ieee80211_link_change_chanreq()` when requested.

### Association request construction

The request path is centered on `ieee80211_send_assoc()`. It computes an SKB size covering common management frame headers, SSID, extra IEs, FILS encryption overhead, WMM, and per-link MLO STA profile content. It builds association or reassociation headers, writes SSID and capability bits, then delegates per-link IE construction to `ieee80211_add_link_elems()`.

`ieee80211_add_link_elems()` emits supported rates, power capability, supported channels, HT/VHT/HE/EHT/UHR/S1G capability elements, 6 GHz regulatory connectivity, vendor iftype elements, and custom user IEs split into the required ordering windows. For MLO, the association link adds a Basic Multi-Link element through `ieee80211_assoc_add_ml_elem()`, which creates per-STA profile subelements for non-association links and uses `ieee80211_add_non_inheritance_elem()` to encode elements present in the outer profile but omitted from inner profiles.

The request can be FILS-encrypted via `fils_encrypt_assoc_req()`. The final request IEs are stored in `ifmgd->assoc_req_ies` for cfg80211 reporting. TX flags request status when hardware supports TX ACK status, and unencrypted association transmission is forced unless an EPP PTK exists.

### Authentication and association state machine

`ieee80211_auth()` sends auth frames, increments tries, handles SAE/EPPKE/IEEE8021X transaction/status details, arms the auth timeout, and unlinks the BSS on final timeout. `ieee80211_rx_mgmt_auth()` validates frame source, algorithm, transaction, and status. Shared-key auth may send a challenge response. SAE anti-clog/H2E/PK cases notify userspace and wait for continuation. Successful auth moves the AP STA to `IEEE80211_STA_AUTH` through `ieee80211_mark_sta_auth()` and waits for association.

`ieee80211_do_assoc()` sends an association request, increments tries, handles max retry timeout and BSS unlinking, and arms the assoc timeout. Association response handling in `ieee80211_rx_mgmt_assoc_resp()` validates BSSID/source, decrypts FILS responses if needed, parses elements, supports temporary comeback status, validates AID, checks MLO Basic Multi-Link data, and calls `ieee80211_assoc_success()` for successful responses.

`ieee80211_assoc_success()` allocates/activates link STA entries for MLO, validates initial advertised TTLM, sets valid/dormant links, prepares channels for non-association links, initializes rates/basic rates, configures link capabilities with `ieee80211_assoc_config_link()`, initializes rate control, moves AP STA to associated/authorized states, applies 4addr if needed, marks the vif associated, and starts beacon/connection monitoring.

`ieee80211_sta_work()` is the convergence point for the main MLME timer and TX status. It shortens auth/assoc waits when TX status says frames were ACKed, retries auth/assoc on timeout, destroys auth/assoc data on final failure or abandoned waits, and handles active connection polling by sending further nullfunc/probe attempts or disconnecting after retry exhaustion.

### Association state setup and teardown

`ieee80211_set_associated()` marks `ifmgd->associated`, populates each successful link with BSS state via `ieee80211_link_set_associated()`, notifies drivers of per-link or vif BSS changes, recalculates PS/SMPS, and turns carrier on.

`ieee80211_set_disassoc()` is the large cleanup path. It optionally sends deauth/disassoc, exits PS, flushes queues, clears AP/BSSID/SSID state, removes or downgrades AP/TDLS station entries, resets ERP/QoS/MU-MIMO/TX power/TPE/TTLM/EPCS/MLO state, cancels timers and delayed work, releases channel contexts, cancels ML reconfiguration, clears links, and notifies driver/cfg80211. `__ieee80211_disconnect()` wraps this for connection-loss and driver-disconnect cases, unlinking BSS entries if the AP appears unreachable.

### CSA and channel switch handling

CSA starts in `ieee80211_sta_process_chanswitch()`, called from beacons, protected/unprotected action frames, and cross-link MLO profiles. It parses CSA/ECSA elements, handles already-active CSA state, treats unprotected public action frames as advisory/quiet-only, rejects band changes or unusable chandefs, tears down TDLS peers, checks driver/channel-context support, calls driver pre-switch, reserves channel contexts, blocks queues if required, notifies cfg80211, and schedules driver or software switch completion.

`ieee80211_csa_switch_work()` finalizes reserved channel contexts or validates software/driver switch completion. `ieee80211_chswitch_post_beacon()` completes CSA after the first beacon on the new channel and notifies cfg80211. Cross-link MLO CSA handling parses per-STA profile subelements from the Basic Multi-Link element and can infer CSA abort/completion from RNR when a deactivated link no longer advertises CSA.

### Power save and QoS

Power-save eligibility depends on configured managed PS, broken AP state, association, lack of active AP probing, beacon availability, and AP STA authorization. `ieee80211_recalc_ps()` allows stack-managed PS only for a single running station vif and no AP vif; hardware dynamic PS support takes a different path. Dynamic PS work checks pending TX and queue stop reasons before entering PS and sends nullfunc when the stack must manage PS null frames.

WMM/TSPEC handling parses AP WMM params, validates AIFSN/CW ranges and complete AC records, applies regulatory limits, stores per-link `tx_conf`, and calls driver `conf_tx`. TSPEC admitted-time accounting can temporarily downgrade an AC to a lower non-ACM AC and restore it later through delayed work.

### Beacon, probe response, and management RX

`ieee80211_sta_rx_queued_mgmt()` dispatches beacon, probe response, auth, deauth, disassoc, assoc response, reassoc response, and CSA action frames. Link selection uses `rx_status->link_id` when valid. `ieee80211_sta_rx_queued_ext()` handles S1G beacons.

Probe responses update BSS info and cancel AP probing if they match the associated AP. Beacon handling is richer: it validates beacon frequency/channel context, handles the pre-association "need beacon" path, updates RSSI averages and CQM/RSSI events, resets beacon monitor and AP probing, parses only a canonical set of IEs via CRC filtering for steady-state updates, validates decrypted SSID, handles TIM-triggered PS-poll/nullfunc, updates P2P NoA, timing/DTIM, BSS info, CSA/cross-link CSA, BSS parameter change counts, WMM, ERP/BSS capability, TWT, bandwidth changes, operating mode notifications, power constraints, ML reconfiguration, advertised TTLM, and driver notifications.

Deauth/disassoc handling validates source/BSSID, routes non-AP-originated frames to TDLS disconnect handling, tears down association if from the current AP, and reports disconnect to cfg80211. Deauth during association abandons assoc data and forwards the frame to cfg80211.

### MLO reconfiguration and TTLM

MLO link removal is parsed from ML reconfiguration elements in beacons. `ieee80211_ml_reconfiguration()` records removed links and schedules `ieee80211_ml_reconf_work()` at the earliest advertised removal timeout. The worker removes links from active/valid/dormant sets, removes AP link STA entries, notifies cfg80211, or disconnects if no usable link remains.

Advertised TTLM parsing requires direction "both", all TIDs present, all TIDs mapping to the same nonzero link set, and optional switch timing. Scheduled switch work applies valid/dormant link changes shortly before AP switch time. Missing advertised TTLM restores default all-valid-link mapping when an advertised map was active.

Negotiated TTLM is initiated through `ieee80211_req_neg_ttlm()`, which validates MLO/AP support, masks against valid links, asks the driver via `drv_can_neg_ttlm()`, applies the mapping locally, sends a protected EHT TTLM request, and starts a short response timeout. Incoming requests are parsed into downlink/uplink maps, validated against valid links, accepted/rejected/suggested via the driver, and applied on accept. A rejected outgoing response or response timeout disconnects.

## Important State

- `sdata->u.mgd.auth_data` and `assoc_data` represent in-progress auth/assoc attempts, including AP address, BSS references, transaction expectations, tries, timeouts, FILS/SAE data, per-link BSS data, and MLO association link identity.
- `sdata->u.mgd.associated` gates most steady-state operations and cleanup paths.
- `sdata->u.mgd.timer` is the shared auth/assoc/probe timeout timer; `bcn_mon_timer` and `conn_mon_timer` drive beacon loss and idle probing.
- `sdata->u.mgd.flags` includes connection polling, MFP/control-port/UAPSD related state, nullfunc ACK state, and other managed station flags.
- Per-link managed state lives in `link->u.mgd`: BSSID, connection mode/settings, beacon availability, DTIM period, beacon CRC, RSSI EWMA counters, WMM/MU-EDCA parameter set counters, CSA state, TPE, P2P NoA index, TDLS channel switch restrictions, and WMM tracking disablement.
- `sdata->vif.valid_links`, `active_links`, `dormant_links`, `suspended_links`, `neg_ttlm`, and `sdata->u.mgd.ttlm_info` model MLO link availability and TID-to-link constraints.
- `sdata->vif.cfg` holds user/driver-facing association identity and MLO capabilities: AP address, SSID, AID, assoc flag, EML capabilities, MLD capabilities, and PS state.
- `link->conf` / `bss_conf` carries driver-facing BSS configuration: channel request, BSS pointer, beacon interval/rate/timing, DTIM, QoS, HE/EHT/UHR support, TWT, TPE, TX power constraints, CSA active flag, BSS parameter change counts, and P2P NoA.

## Dependencies

This chunk depends heavily on mac80211 internal structures and helpers from `ieee80211_i.h`, driver operations from `driver-ops.h`, rate helpers from `rate.h`, LED helpers from `led.h`, and FILS AEAD helpers from `fils_aead.h`. It calls cfg80211 for BSS references, channel definitions, RNR iteration, MLME notifications, association response/failure reporting, channel switch notifications, CQM events, MLO reconfiguration notifications, and EPCS state. It uses kernel facilities for timers, wiphy work/delayed/hrtimer work, RCU, skb allocation/building, CRC32, unaligned access, module params, and lockdep.

Driver dependencies include `drv_mgd_prepare_tx()`, `drv_mgd_complete_tx()`, `drv_pre_channel_switch()`, `drv_channel_switch()`, `drv_post_channel_switch()`, `drv_abort_channel_switch()`, `drv_channel_switch_rx_beacon()`, `drv_conf_tx()`, `drv_can_neg_ttlm()`, `drv_tx_frames_pending()`, `drv_sta_set_4addr()`, and `ieee80211_hw_config()`. Many paths are conditional on hardware flags such as `STRICT`, `REPORTS_TX_ACK_STATUS`, `PS_NULLFUNC_STACK`, `CONNECTION_MONITOR`, `SUPPORTS_PS`, `SUPPORTS_DYNAMIC_PS`, `CHANCTX_STA_CSA`, `TIMING_BEACON_ONLY`, and `DISALLOW_PUNCTURING`.

## Risks and Edge Cases

- Several paths intentionally tolerate broken APs unless `STRICT` is set: missing assoc response elements, bad VHT/HE MCS sets, all-zero HE basic MCS, invalid/odd HT/VHT operation data, and capability supersets in association requests.
- `run_again()` only advances the main timer earlier; callers must remember to requeue later timeouts after work runs. A missed `run_again()` could stall auth/assoc/probe retries.
- The shared station state machine relies on wiphy locking (`lockdep_assert_wiphy()` appears throughout). Paths touching RCU-protected BSS IEs, link pointers, or station link pointers must keep RCU lifetime rules; several functions copy BSS IEs before parsing outside the lock.
- Channel-mode negotiation repeatedly frees and reparses elements as the connection mode decreases. Any future mode extension must preserve the monotonic decrease property or risk nontermination.
- CSA handling explicitly distrusts unprotected public action frames but may temporarily block TX queues for quiet mode. CSA failure paths set `csa_active`/`blocked_tx` so disconnect cleanup knows not to transmit when TX is blocked.
- Beacon CRC filtering means most beacon updates are skipped unless selected IEs or tracked vendor attributes change. Any newly important beacon element must be added to `care_about_ies` or handled outside the CRC path.
- MLO cross-link CSA has a FIXME about incorrect timing; active links rely on their own beacons, but inactive link CSA timing can be approximate.
- TTLM handling disconnects on parse/apply failures and outgoing negotiated TTLM rejection/timeout. That is conservative but high-impact.
- `ieee80211_set_disassoc()` is broad cleanup code. Missed new per-link or per-vif state can leak across reconnects; this chunk already clears many MLO, TTLM, TPE, EPCS, PS, WMM, CSA, and AP power fields.
- The chunk ends before the full PM quiesce logic. Any suspend interaction with auth/assoc/associated state continues beyond line 8937.

## Unresolved Cross-Chunk References

- `ieee80211_mgd_quiesce()` begins at line 8925 and is incomplete in this chunk. Its behavior for in-progress auth/assoc and associated suspend/quiesce cleanup must be read from the next chunk.
- Later public APIs after line 8937 likely initialize or externally drive state touched here, including station setup/restart/stop, managed auth/assoc/deauth/disassoc entry points from cfg80211, RSSI report configuration, ML reconfiguration response processing, and EPCS action handling.
- Helper implementations used but not defined in this chunk include frame construction/parsing helpers, channel context management, STA allocation/state functions, TDLS teardown, SMPS recalculation, cfg80211 notification internals, FILS encryption/decryption, and HE/EHT/UHR capability conversion helpers.
- MLO add-link reconfiguration data (`sdata->u.mgd.reconf.add_links_data`) is consumed here in `ieee80211_assoc_config_link()` and reset in `ieee80211_ml_reconf_reset()`, but the flow that creates it is outside this line range.


### chunk_97a19a0786f0_0002 lines 8938-11325

# Chunk Research: chunk_97a19a0786f0_0002

Source path: `sources/linux/net/mac80211/mlme.c`
Line range: 8938-11325

## Scope

This chunk covers the managed STA MLME connection-control tail in `net/mac80211/mlme.c`. It starts inside `ieee80211_mgd_quiesce()` under `CONFIG_PM`, then covers STA restart/setup helpers, authentication and association entry points, local deauth/disassoc/stop handling, CQM/RSSI notification exports, MLO link reconfiguration request/response handling, and EPCS enable/teardown handling.

The range ends at the end of `ieee80211_process_epcs_teardown()`. It does not include the earlier beacon monitoring, authentication frame transmission, association response processing, link setup internals, or later file-level code, so several helpers invoked here are cross-chunk dependencies.

## APIs And Entry Points

- `ieee80211_mgd_quiesce()` is partially visible from line 8938. It handles suspend-time cleanup of in-flight authentication/association state and forces deauthentication if a connection slipped in during suspend.
- `ieee80211_sta_restart()` handles resume/hardware-restart disconnect requests via `IEEE80211_SDATA_DISCONNECT_RESUME` and `IEEE80211_SDATA_DISCONNECT_HW_RESTART`.
- `ieee80211_sta_setup_sdata()` initializes managed-interface work items, timers, power-save/U-APSD defaults, TDLS teardown state, and multicast sequence tracking.
- `ieee80211_mgd_setup_link()` initializes per-link managed state: BSSID storage binding, SMPS defaults/work, CSA switch work, TPE clearing, and link-local address selection from association/reconfiguration data or a random address.
- `ieee80211_mlme_notify_scan_completed()` restarts STA timers on running interfaces after scan completion.
- `ieee80211_mgd_auth()` is the cfg80211/mac80211 authentication hook. It translates nl80211 auth types, builds `ieee80211_mgd_auth_data`, prepares AP STA/link/channel state, starts authentication, and takes a BSS reference on success.
- `ieee80211_mgd_assoc()` is the association hook. It builds `ieee80211_mgd_assoc_data`, validates BSS/MLD constraints, prepares per-link connection modes/capabilities, configures association flags, calls connection preparation, and schedules MLME progress.
- `ieee80211_mgd_deauth()` and `ieee80211_mgd_disassoc()` implement local deauthentication/disassociation requests for in-progress auth, in-progress assoc, or established connection state.
- `ieee80211_mgd_stop_link()` and `ieee80211_mgd_stop()` cancel managed work and free pending auth/assoc/TDLS/association-IE state.
- `ieee80211_cqm_rssi_notify()`, `ieee80211_cqm_beacon_loss_notify()`, `ieee80211_enable_rssi_reports()`, and `ieee80211_disable_rssi_reports()` are exported driver-facing APIs that bridge mac80211 events/configuration to cfg80211 or internal managed RSSI thresholds.
- `ieee80211_process_ml_reconf_resp()` consumes protected EHT MLO link reconfiguration responses.
- `ieee80211_mgd_assoc_ml_reconf()` is the cfg80211-triggered MLO link reconfiguration request path for adding/removing links.
- `ieee80211_mgd_set_epcs()`, `ieee80211_process_epcs_ena_resp()`, and `ieee80211_process_epcs_teardown()` handle EPCS enable request, response parsing, and teardown.

Static helper APIs in this chunk include SMPS work wrappers, MLO reconf timeout work, connection preparation, CSA detection in BSS IEs, userspace selector parsing, association-link setup, AP HT/VHT capability extraction, MLD extended capability detection, ML reconf request frame construction, EPCS support checks, and ML EPCS subelement parsing.

## Control Flow

Suspend/restart flow begins with quiesce cleanup. If `auth_data` or `assoc_data` exists, the code sends/reports a deauth frame, destroys pending state, and reports the MLME management frame to cfg80211. If association completed during the suspend race window and WoWLAN is not active, it synthesizes a deauth request and routes it through `ieee80211_mgd_deauth()`. Restart later checks driver-set disconnect flags and calls `ieee80211_sta_connection_lost()`.

Authentication flow in `ieee80211_mgd_auth()` maps `req->auth_type` to a WLAN auth algorithm, rejects unsupported/FIPS-disallowed cases, rejects auth while an association is active, and rejects BSSes with CSA/ECSA in progress. It allocates a variable-sized `auth_data`, copies AP MLD/BSSID, auth transaction/status payload, optional IEs, optional WEP/shared key material, and userspace selectors. Continuation of SAE/EPPKE auth can preserve peer-confirmed state and mark the STA authenticated before sending the next auth frame. If already associated, the old connection is torn down locally. The flow then determines STA mode, calls `ieee80211_prep_connection()`, logs the selected local address, invokes `ieee80211_auth()`, and refs the BSS on success.

Association flow in `ieee80211_mgd_assoc()` allocates `assoc_data` sized for the common request IE plus per-link STA-profile elements. It rejects BSSes undergoing CSA, extracts SSID from BSS IEs, records AP MLD address or BSSID, and conditionally includes extended MLD capabilities only in strict mode or when the AP advertised the corresponding field. If currently associated, it locally disconnects first. For MLO requests it rejects legacy disable flags, non-WMM links, S1G links, and links whose negotiated mode is below EHT; for non-MLO it handles S1G, WMM, 6 GHz mandatory HE/HT constraints, and a single link. It copies HT/VHT/S1G masks, FILS data, MFP/RRM/control-port policy, U-APSD state, SSID, and AP address, then sets `ifmgd->assoc_data`, validates non-association links with `ieee80211_prep_channel()`, calls `ieee80211_prep_connection()` for the association link, optionally waits for a beacon when the hardware needs DTIM before association, schedules MLME work with `run_again()`, and destroys matching auth state after association begins.

`ieee80211_prep_connection()` is the shared auth/assoc setup path. It normalizes MLO versus non-MLO link IDs, optionally reuses an existing AP STA for association, creates the vif link set, allocates STA/link STA state if needed, initializes link STA parameters from the BSS, stores BSSID/timing/DTIM data, prepares channel/context/rate settings, notifies drivers of BSSID/basic-rate/beacon-interval changes, inserts the STA entry, and cancels scans that could interfere with connection. Its error path releases channels, destroys temporary MLO STA state when needed, and resets vif links.

Local disconnect flows are state-sensitive. `ieee80211_mgd_deauth()` first matches pending auth, then pending assoc, then established association, preparing driver TX around pending MLME frames for auth/assoc aborts. `ieee80211_mgd_disassoc()` only accepts a matching established AP address and sends a disassociation frame through `ieee80211_set_disassoc()`.

MLO reconfiguration request flow validates MLD/reconfiguration support and excludes concurrent operations. It prepares add-link metadata, validates EHT/WMM/non-S1G constraints and U-APSD compatibility, pre-validates channels, removes links locally before frame exchange when requested, builds a protected EHT link reconfiguration action frame, transmits it, records pending `added_links`, `removed_links`, and `add_links_data`, then arms a short association timeout. Response flow checks MLD state, action length, dialog token, and pending changed links; validates that every changed link appears once; treats failed removal as fatal; drops failed additions from the pending mask; consumes group key data; allocates/activates added STA links; configures link channel/association/QoS state; notifies driver/cfg80211; resets reconf state; or disconnects on malformed/inconsistent responses.

EPCS flow requires an MLD where every valid link advertises EPCS support. Enabling sends a protected EHT EPCS enable request with a dialog token; disabling sends teardown and immediately updates local state. Enable responses validate token/status, parse action-frame IEs, process per-link ML EPCS WMM parameters, notify QoS changes, and mark EPCS enabled. Teardown indications clear EPCS if currently enabled.

## State And Data

Primary mutable state is held in `struct ieee80211_sub_if_data`, `struct ieee80211_if_managed`, `struct ieee80211_link_data`, `struct ieee80211_vif`, and AP `sta_info`/`link_sta_info` objects.

Connection-progress state includes `ifmgd->auth_data`, `ifmgd->assoc_data`, `ifmgd->associated`, `sdata->vif.cfg.ap_addr`, per-link `link->u.mgd.conn`, `link->u.mgd.bssid`, `link->conf->addr`, BSS timing fields, DTIM/beacon flags, and pending timers/work. Auth/assoc allocation stores variable-length request IEs inline, so `ie_pos` advances through common and per-link element storage.

Capability and policy state includes userspace membership selectors, HT/VHT/S1G capability masks, MFP/RRM/control-port flags, U-APSD enablement and queue/SP length, SMPS requested/current mode, power-save thresholds, EPCS flags/dialog token, and MLO reconfiguration masks.

MLO link state is represented by `sdata->vif.valid_links`, `active_links`, `dormant_links`, per-link `bss` pointers in assoc/reconf data, per-link random/local addresses, and AP link STA allocations. Link removal can change active links before `valid_links` changes to keep at least one usable non-dormant link.

The code relies on wiphy serialization: many entry points assert or assume the wiphy mutex, use `sdata_dereference()`/`rcu_dereference()` for protected link/BSS IE access, and cancel work through wiphy work APIs.

## Dependencies

This chunk depends heavily on cfg80211 request/notification contracts: `cfg80211_auth_request`, `cfg80211_assoc_request`, `cfg80211_deauth_request`, `cfg80211_disassoc_request`, `cfg80211_ml_reconf_req`, `cfg80211_mlo_reconf_done_data`, `cfg80211_ref_bss()`, `cfg80211_tx_mlme_mgmt()`, `cfg80211_cqm_*_notify()`, `cfg80211_links_removed()`, and `cfg80211_mlo_reconf_add_done()`.

It depends on mac80211 internals for STA/link lifecycle and driver notifications: `sta_info_alloc*()`, `sta_info_insert()`, `sta_info_get()`, `sta_info_destroy_addr()`, `ieee80211_sta_allocate_link()`, `ieee80211_sta_activate_link()`, `ieee80211_sta_remove_link()`, `ieee80211_vif_set_links()`, `ieee80211_set_active_links()`, `ieee80211_link_info_change_notify()`, `ieee80211_vif_cfg_change_notify()`, `ieee80211_recalc_ps*()`, `ieee80211_recalc_smps()`, and driver prepare/complete TX hooks.

IE parsing/building dependencies include `ieee80211_bss_get_elem()`, `cfg80211_find_elem()`, `cfg80211_find_ext_elem()`, `for_each_element_extid()`, `for_each_mle_subelement()`, `cfg80211_defragment_element()`, `ieee802_11_parse_elems()`, `ieee80211_get_dtim()`, `ieee80211_mle_type_ok()`, `ieee80211_add_link_elems()`, `ieee80211_add_wmm_info_ie()`, and `ieee80211_fragment_element()`.

Hardware/feature dependencies include `ieee80211_hw_check()` flags such as `STRICT`, `TIMING_BEACON_ONLY`, `NEED_DTIM_BEFORE_ASSOC`, `PS_NULLFUNC_STACK`, and `CONNECTION_MONITOR`; wiphy dynamic SMPS support; iftype extended capabilities for EML/MLD fields; per-band HT/VHT support; and AP BSS flags such as WMM, U-APSD, corrupt beacon/probe data, CSA/ECSA, and EPCS support.

## Risks And Edge Cases

- The chunk starts mid-function at line 8938, so the exact entry condition and local declarations for `ieee80211_mgd_quiesce()` are only partly visible.
- `ieee80211_prep_connection()` resets vif links to zero on several failures. Callers must only enter it after setting auth/assoc state such that the cleanup path is valid.
- MLO auth/assoc setup warns and fails if valid or active links already exist when no AP STA is being reused; incorrect caller sequencing can trigger link-state destruction.
- BSS IE access assumes cfg80211-provided structures are consistent. Some paths dereference fallback `proberesp_ies` after beacon IEs are absent, relying on surrounding BSS invariants.
- CSA/ECSA detection ignores zero-count switches and switches to the current channel without quiet mode; probe-response ECSA can also be ignored when marked stuck. This avoids false rejection but may permit connection during ambiguous AP channel-switch state.
- Authentication continuation is subtle: SAE preserves `peer_confirmed`, SAE/EPPKE can mark the STA authenticated based on transaction numbers, and auth data destruction takes a `cont_auth` flag that changes cleanup behavior.
- Association data owns copied common/per-link IEs, but MLO reconf add-link data stores `req->add_links[link_id].elems` by pointer. Lifetime must be guaranteed by the request/reconfiguration flow until the transmitted frame is built and pending data is no longer needed.
- MLO link removal is applied locally before the AP response. If the AP rejects removal, the response handler disconnects because local state has already been changed.
- MLO add-link response parsing requires group key data whenever additions remain, but the data is skipped for userspace processing; coordination with cfg80211/userspace is external to this chunk.
- `ieee80211_build_ml_reconf_req()` precomputes SKB size from helper size estimates and then appends fragmented elements. Size-estimate correctness is critical because the builder uses direct `skb_put*()` calls.
- EPCS enable response length is not explicitly checked in this chunk before reading dialog token/status and computing `ies_len`; callers must ensure action-frame minimum length validation before this function is reached.
- RSSI thresholds are scaled by a hard-coded factor of 16 to match the averaging algorithm. Any external change to the averaging scale requires matching updates here.
- Several work/timer cancellation paths stop visible work items but rely on other disconnect helpers for complete state cleanup. Cross-chunk teardown ordering matters.

## Unresolved Cross-Chunk References

- The start of `ieee80211_mgd_quiesce()` and the monitor/timer helpers immediately before line 8938 are outside this chunk.
- Definitions and cleanup semantics for `ieee80211_destroy_auth_data()`, `ieee80211_destroy_assoc_data()`, `ieee80211_set_disassoc()`, `ieee80211_report_disconnect()`, `ieee80211_sta_connection_lost()`, and `__ieee80211_disconnect()` are outside this range.
- The frame-construction/transmission details for authentication and association, including `ieee80211_auth()`, association request generation, response processing, and `run_again()` work handling, are not visible here.
- Capability negotiation helpers such as `ieee80211_determine_our_sta_mode_auth()`, `ieee80211_determine_our_sta_mode_assoc()`, `ieee80211_determine_our_sta_mode()`, `ieee80211_prep_channel()`, `ieee80211_mgd_setup_link_sta()`, and `ieee80211_assoc_config_link()` are invoked but not defined in this chunk.
- MLO reconf reset/timeout interactions depend on `ieee80211_ml_reconf_reset()` and the hrtimer/work path initialized earlier/later outside this range.
- EPCS state transitions depend on `ieee80211_epcs_teardown()` and `ieee80211_epcs_changed()`, whose full effects are not visible here.
- The cfg80211/mac80211 callers are needed to confirm length validation before `ieee80211_process_epcs_ena_resp()` and `ieee80211_process_epcs_teardown()`.

