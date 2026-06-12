# Research: sources/linux/drivers/net/wireless/ath/ath10k/qmi.h

## Purpose

`qmi.h` defines the ath10k QMI client interface used by SNOC/WCN3990-style devices to coordinate firmware bring-up with the WLAN firmware service. It declares QMI state, event types, memory-region metadata, firmware identity fields, calibration storage, WLAN enable configuration, and public QMI operations.

## Important APIs/Data Structures

- `enum ath10k_qmi_driver_event_type` enumerates server arrive/exit, firmware ready/down, MSA ready, and max event values.
- `struct ath10k_msa_mem_info` records physical address, size, and secure flag for MSA memory regions returned by firmware.
- `struct ath10k_qmi_chip_info`, `ath10k_qmi_board_info`, and `ath10k_qmi_soc_info` store capability response identity fields.
- `struct ath10k_qmi_cal_data` stores calibration id, total size, and data pointer for up to `MAX_NUM_CAL_V01` items.
- `struct ath10k_tgt_pipe_cfg`, `ath10k_svc_pipe_cfg`, and `ath10k_shadow_reg_cfg` mirror CE target, service-pipe, and shadow-register config passed to WLAN firmware.
- `struct ath10k_qmi_wlan_enable_cfg` groups CE and shadow register config arrays for `ath10k_qmi_wlan_enable()`.
- `struct ath10k_qmi` contains the QMI handle, QRTR socket address, ordered event worker, event list/lock, MSA regions, firmware/chip/board/SOC information, calibration cache, device-tree quirks, and init/deinit state.
- Public APIs: `ath10k_qmi_init()`, `ath10k_qmi_deinit()`, `ath10k_qmi_wlan_enable()`, `ath10k_qmi_wlan_disable()`, and `ath10k_qmi_set_fw_log_mode()`.

## Control Flow

The header supports a flow where SNOC code initializes QMI with an ath10k core pointer and MSA size, waits for QMI server events, uses capability/MSA/board-data exchanges to prepare firmware, enables WLAN mode with CE configuration, optionally toggles firmware logging, disables WLAN mode during shutdown, and deinitializes the QMI handle and event worker.

## Dependencies

`qmi.h` includes Linux QMI and QRTR headers and the generated `qmi_wlfw_v01.h` schema. It depends on ath10k core types through function signatures and stored pointers, and on little-endian fixed-width layouts for CE-related configuration structures.

## Integration Points

This header is the integration boundary between ath10k SNOC bus code and the WLFW QMI protocol implementation in `qmi.c`. It also ties the generated WLFW message definitions to higher-level ath10k operations by converting driver CE configuration into QMI request payloads.

## Risks

The CE configuration structures use little-endian fields and are copied into WLFW messages; mismatched sizes or endian handling would break firmware configuration. `struct ath10k_qmi` owns asynchronous QMI events and workqueue state, so init/deinit ordering must prevent events after free. The constants for maximum memory regions, timestamps, build ids, and calibration entries must stay compatible with WLFW protocol limits.

## Test/Build Signals

Build signals include successful compilation against Linux QRTR/QMI APIs and the generated WLFW schema. Runtime signals include QMI service discovery, ordered event handling, valid capability fields, successful WLAN enable/disable requests, firmware log mode requests, MSA permission handoff, and clean QMI deinit with no pending work or event-list leaks.
