# Research: sources/linux/drivers/net/wireless/ath/ath11k/qmi.h

## Purpose
This header defines the ath11k QMI WLFW protocol contract used by `qmi.c` and bus/core code. It declares constants, event types, target memory structures, target capability structures, QMI request/response payload layouts, and the public QMI service/firmware lifecycle API.

## Important APIs/Data Structures
Important driver structures are `struct ath11k_qmi`, `struct ath11k_qmi_driver_event`, `struct ath11k_qmi_ce_cfg`, `struct target_mem_chunk`, `struct target_info`, and `struct m3_mem_region`.

The header defines QMI file/BDF/event enums, memory region type constants, service IDs/versions/instances, timeouts, max response/data sizes, and many WLFW message structures: host capabilities, indication registration, memory request/response, firmware indications, target capabilities, device info, BDF download, M3 info, WLAN mode/config/INI, CE pipe config, service pipe config, and shadow register config. Public functions are `ath11k_qmi_firmware_start`, `ath11k_qmi_firmware_stop`, `ath11k_qmi_init_service`, `ath11k_qmi_deinit_service`, `ath11k_qmi_free_resource`, and `ath11k_qmi_fwreset_from_cold_boot`.

## Control Flow
The header does not implement control flow, but it models the QMI boot sequence: initialize service, handle server and indication events, satisfy memory requests, download board/calibration/M3 data, start firmware mode, stop firmware mode, and free resources during teardown or recovery.

## Dependencies
It includes Linux mutex and Qualcomm QMI headers and forward-declares `struct ath11k_base`. Many structures use kernel list, workqueue, spinlock, waitqueue, DMA address, and QRTR/QMI types through transitive includes in users.

## Integration Points
`qmi.c` uses this as its primary protocol definition. `pci.c` fills `ath11k_qmi_ce_cfg` from hardware parameters before QMI firmware startup. Core and HIF code call the declared service and firmware lifecycle APIs. Coredump code reads `target_mem_chunk` entries to include remote memory regions.

## Risks
The message structures and max lengths must match firmware's QMI schema exactly. Constants such as service instance IDs, memory region types, fixed CALDB address, and max segment count are cross-component ABI values. `struct ath11k_qmi` owns asynchronous event and memory resources, so initialization and teardown callers must observe its lifetime.

## Test/Build Signals
Compile coverage should catch QMI schema declaration drift with `qmi.c`. Runtime tests should validate QMI boot on each supported service instance, memory request handling up to `ATH11K_QMI_WLANFW_MAX_NUM_MEM_SEG_V01`, BDF/regdb/caldata transfer, firmware mode transitions, cold-boot calibration, and resource cleanup during recovery and module removal.
