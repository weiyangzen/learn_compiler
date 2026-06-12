# Research: sources/linux/drivers/net/wireless/ath/ath12k/qmi.c

## Purpose

This file implements ath12k's QMI control protocol with WLAN firmware. It defines QMI message encoders, sends host/firmware capability and configuration requests, handles firmware memory requests, downloads board/regdb/calibration/M3/aux firmware data, processes QMI indications through an ordered event workqueue, and coordinates MLO host capability across hardware groups.

## Important APIs/Data Structures

- QMI element-info arrays describe every request, response, indication, and nested structure used by the WLAN firmware service.
- `ath12k_qmi_init_service()` creates the QMI handle, ordered event workqueue, event list, and QRTR service lookup.
- `ath12k_qmi_firmware_start()` sends WLAN INI, WLAN config, and firmware mode requests; `ath12k_qmi_firmware_stop()` sends mode off.
- `ath12k_qmi_host_cap_send()`, `ath12k_qmi_phy_cap_send()`, `ath12k_qmi_request_target_cap()`, and `ath12k_qmi_fw_ind_register_send()` negotiate capabilities and indications.
- `ath12k_qmi_alloc_target_mem_chunk()`, `ath12k_qmi_assign_target_mem_chunk()`, and `ath12k_qmi_respond_fw_mem_request()` manage target-requested memory.
- `ath12k_qmi_load_bdf_qmi()`, `ath12k_qmi_wlanfw_m3_info_send()`, and `ath12k_qmi_wlanfw_aux_uc_info_send()` download firmware-side assets or provide DMA addresses.

## Control Flow

QMI service initialization registers QRTR lookup for the configured WLAN firmware service instance. When a server arrives, the QMI ops callback connects the socket and posts `SERVER_ARRIVE`. Event work then requests PHY capability, registers firmware indications, blocks further host-cap progress until all devices in the hardware group have valid radio counts, and eventually posts `HOST_CAP`.

Firmware memory indications copy requested segment metadata into `ab->qmi.target_mem`, allocate DMA memory or assign reserved memory, and post `REQUEST_MEM`. The event worker responds with physical addresses. When firmware reports memory ready, event work requests target capabilities, downloads regdb and board data, optionally calibration data, sends M3 info, and optionally sends aux microcode info.

Firmware ready indications clear QMI failure state. The first ready event calls `ath12k_core_qmi_firmware_ready()` and marks completion; later ready events during reset queue restart work. Server exit marks crash flush. Deinit releases the QMI handle, cancels/destroys the event workqueue, and frees target, M3, and aux memory.

## Dependencies

- Linux QMI/QRTR, firmware loading, DMA coherent memory, reserved memory, workqueue, spinlock, mutex, and socket APIs.
- ath12k core, firmware, ACPI/SMBIOS board-data selection, hardware group/MLO state, debug, HAL reset stats, and QMI CE configuration supplied by bus code.
- QMI message IDs, service IDs, and limits from `qmi.h`.

## Integration Points

- PCI setup fills `ab->qmi.ce_cfg` and service instance ID before `ath12k_qmi_init_service()`.
- Core firmware boot waits for QMI events and calls firmware start/stop around mode transitions.
- Firmware file resolution integrates with `ath12k_core_fetch_bdf()`, `ath12k_core_fetch_regdb()`, calibration file requests, bundled firmware-N assets, and legacy separate M3/aux files.
- MLO integration coordinates `ag->mlo_capable`, per-device `num_radios`, hardware link IDs, and shared MLO memory chunks across all devices in a hardware group.
- Recovery integrates through QMI fail, crash-flush, firmware-ready-complete, recovery, restart, and unregistering flags.

## Risks

- The file is event-driven and ordered; changing event posting or blocking can deadlock multi-device MLO host-cap negotiation or start devices before all radio counts are known.
- Target memory handling has multiple modes: dynamic DMA, delayed retry for oversized chunks, fixed reserved memory, and shared MLO memory. Incorrect freeing or reuse can corrupt firmware memory across recovery/resume.
- QMI transactions rely on fixed message lengths and element-info descriptors. Structure/descriptor mismatches cause protocol failure that may only appear at runtime.
- Firmware asset download chunks are capped by `QMI_WLANFW_MAX_DATA_SIZE_V01`; incorrect segment accounting can truncate board/regdb/calibration data.
- Several helpers are marked `noinline_for_stack`, indicating high stack pressure if refactored carelessly.

## Test/Build Signals

- Build signal: QMI element-info arrays match the request/response structs and message IDs declared in `qmi.h`.
- Boot signal: QRTR service arrives, firmware indications register, host capability succeeds, memory requests are answered, BDF/regdb/M3 transfers complete, WLAN mode starts, and firmware-ready calls core ready handling.
- MLO signal: multi-device hardware groups wait until all `num_radios` values are valid and advertise coherent chip/link IDs.
- Recovery signal: repeated firmware-ready events during reset queue restart, and deinit frees all QMI-owned memory without leaks.
