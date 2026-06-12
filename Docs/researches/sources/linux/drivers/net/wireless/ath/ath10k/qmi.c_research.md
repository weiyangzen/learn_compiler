# Research: sources/linux/drivers/net/wireless/ath/ath10k/qmi.c

## Purpose

`qmi.c` implements the ath10k WLFW QMI client for SNOC/WCN3990-style devices. It discovers the WLAN firmware QMI service, registers for firmware indications, sends host/MSA/capability/configuration requests, manages MSA memory permissions through Qualcomm SCM, downloads board data and calibration metadata, exposes WLAN enable/disable and firmware-log controls, and forwards firmware up/down indications to ath10k SNOC/core code.

## Important APIs/Data Structures

- `ATH10K_QMI_CLIENT_ID`, `ATH10K_QMI_TIMEOUT`, and SMEM image-version constants define client identity, request timeout, and firmware-version SMEM placement.
- MSA helpers map/unmap memory regions between HLOS, MSS_MSA, WLAN, and WLAN_CE VMIDs.
- Synchronous QMI send helpers include MSA info, MSA ready, BDF download, calibration report, WLAN mode, WLAN config, capability, host capability, firmware log INI, and indication registration.
- Public APIs: `ath10k_qmi_init()`, `ath10k_qmi_deinit()`, `ath10k_qmi_wlan_enable()`, `ath10k_qmi_wlan_disable()`, and `ath10k_qmi_set_fw_log_mode()`.
- `qmi_msg_handler` registers FW-ready and MSA-ready indication callbacks.
- `ath10k_qmi_ops` registers new-server and deleted-server callbacks.
- The ordered event queue uses `struct ath10k_qmi_driver_event`, `event_list`, `event_lock`, `event_work`, and `event_wq`.

## Control Flow

Initialization allocates `struct ath10k_qmi`, records it in SNOC-private state, reads device-tree quirks for fixed MSA permissions and absent MSA-ready indications, initializes the QMI handle with WLFW handlers, creates an ordered workqueue, and adds a lookup for WLFW service id/version. When the service appears, `ath10k_qmi_new_server()` connects the QRTR socket and posts a server-arrive event.

The event worker serializes driver events. On server arrival it registers indications; if firmware is already ready it immediately forwards FW-ready. Otherwise it optionally sends host capabilities, sends MSA memory info, waits briefly for a known security-sensitive window, maps MSA permissions, sends MSA-ready, and asks for firmware capabilities. On MSA-ready it fetches the board file using QMI chip/board ids, downloads the BDF in `QMI_WLFW_MAX_DATA_SIZE_V01` chunks, and sends calibration report metadata. On FW-ready it forwards an SNOC firmware-ready indication. On server exit it removes MSA permissions, frees board files, optionally triggers a crash dump, and reports firmware down.

`ath10k_qmi_wlan_enable()` sends WLAN CE/shadow-register config first, then requests the requested WLFW driver mode. `ath10k_qmi_wlan_disable()` requests off mode. Deinit marks the state as deinit, releases the QMI handle, cancels event work, destroys the workqueue, frees the QMI object, and clears the SNOC pointer.

## Dependencies

The file depends on Linux completion, device, debugfs, idr, OF, module, net, platform, Qualcomm SCM, Qualcomm SMEM, QRTR, socket, and string APIs. Internal ath10k dependencies include `debug.h`, `snoc.h`, ath10k core board-file helpers, SNOC firmware indication/crash hooks, and the generated `qmi_wlfw_v01` request/response schemas.

## Integration Points

SNOC code calls QMI init/deinit and WLAN enable/disable. QMI service events call back through Linux QMI/QRTR into this client, then the ordered worker calls ath10k SNOC indication helpers. Capability responses populate `ar->id` and firmware metadata used to fetch the correct board file. Board data comes from ath10k core firmware loading and is streamed to firmware over QMI. MSA memory setup integrates with `ar->msa` and Qualcomm SCM security ownership.

## Risks

Most QMI requests are synchronous and timeout after `ATH10K_QMI_TIMEOUT`, so service stalls can block the event worker. MSA permission handoff must validate firmware-provided regions carefully; this code checks range and unwinds partial mappings, but incorrect region metadata could still prevent firmware boot. BDF download treats a final malformed-message result as non-fatal for known CRC behavior, which is compatibility-sensitive. Event posting uses `GFP_ATOMIC` and can fail silently to higher layers if allocation fails. Deinit must coordinate with QMI del-server behavior so server-exit work is not posted after the handle is being released.

## Test/Build Signals

Build signals include successful linkage with QMI, QRTR, SCM, SMEM, SNOC, and generated WLFW schema symbols. Runtime signals include QMI lookup and connect logs, successful indication registration, MSA info and permission setup, capability logging, board-file fetch by QMI ids, segmented BDF download completion, calibration report success, FW-ready and FW-down indications reaching SNOC, clean handling of missing host-cap support, and clean deinit without pending event work.
