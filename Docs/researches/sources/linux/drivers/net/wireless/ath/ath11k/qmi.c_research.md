# Research: sources/linux/drivers/net/wireless/ath/ath11k/qmi.c

## Purpose
This file implements ath11k's QMI WLFW control channel. It defines QMI element encoders/decoders, registers for firmware indications, advertises host capabilities, responds to firmware memory requests, loads board/regdb/calibration/M3 data, requests target capabilities/device info, starts and stops firmware modes, handles cold-boot calibration, and serializes asynchronous QMI events through an ordered workqueue.

## Important APIs/Data Structures
Public entry points are `ath11k_qmi_init_service`, `ath11k_qmi_deinit_service`, `ath11k_qmi_free_resource`, `ath11k_qmi_firmware_start`, `ath11k_qmi_firmware_stop`, and `ath11k_qmi_fwreset_from_cold_boot`. The module parameter `cold_boot_cal` controls cold-boot calibration support.

Static QMI metadata is represented by many `qmi_elem_info` arrays for host capability, indication registration, memory request/response, capability/device info, BDF download, M3 info, WLAN mode/config/INI, and indications. Runtime state lives in `struct ath11k_qmi` from `qmi.h`, including the QMI handle, QRTR socket address, event queue/workqueue, CE config, target memory chunks, target info, M3 memory, service instance ID, and cold-boot wait queue.

## Control Flow
Service initialization clears target state, initializes the QMI handle with message handlers and server callbacks, creates an ordered event workqueue, and adds a WLFW service lookup. When a server arrives, QMI connects to QRTR, posts `SERVER_ARRIVE`, registers indications, sends host capabilities, and for fixed-memory targets may immediately load BDF.

Memory request indications copy firmware segment requests into `target_mem`, assign fixed reserved memory or allocate DMA chunks, then post `REQUEST_MEM`. Memory-ready indications trigger capability/device-info requests, optional regdb download, board/caldata download, and M3 info. Firmware init/ready events clear recovery flags, run cold-boot calibration when required, call core firmware-ready handling, or queue restart work after recovery.

## Dependencies
The implementation depends on Linux QMI/QRTR, firmware loading, DMA coherent allocation, device-tree reserved memory, ioremap, ELF detection, ath11k core firmware/BDF helpers, HIF power cycling, CE/QMI configuration prepared by bus code, and hardware parameters that describe memory modes, fixed BDF addresses, M3 support, shadow registers, diagnostic events, and cold-boot behavior.

## Integration Points
`pci.c` prepares QMI CE config and calls core initialization that starts the QMI service. MHI/PCI power-up must happen before firmware can expose the WLFW QMI service. Core recovery uses QMI server-exit and firmware-init events to move between crash flush, recovery, restart, and registered states. Board data and regdb downloads feed firmware before WLAN mode is enabled.

## Risks
The QMI message layouts are firmware ABI definitions; field size, TLV, and max-length mistakes break boot. Memory request handling has complicated fixed-memory, delayed-allocation, and reuse paths where size/type mismatches must not leak DMA memory. `ath11k_qmi_msg_mem_request_cb` warns on invalid segment lengths but still assigns `mem_seg_count`, so malformed firmware input is sensitive. Event handling is asynchronous and must respect unregistering/QMI-failure flags. Cold-boot waits can delay boot for up to `ATH11K_COLD_BOOT_FW_RESET_DELAY`.

## Test/Build Signals
Build requires QMI, firmware loader, device tree, DMA, and ath11k core/HIF support. Runtime signals include WLFW service discovery, successful host-cap and indication registration requests, memory response acceptance, target capability logging, BDF/regdb/caldata download, M3 info transfer, WLAN mode start/stop, cold-boot calibration completion or timeout behavior, recovery after server exit, and clean deinit freeing QMI, DMA, ioremap, and M3 resources.
