# Research: sources/linux/drivers/net/wireless/ath/ath12k/qmi.h

## Purpose

This header defines the ath12k WLAN firmware QMI protocol contract: service IDs, message sizes, event types, firmware file/memory types, QMI request/response/indication structures, element-info declarations, and the public QMI service APIs used by core and bus code.

## Important APIs/Data Structures

- `struct ath12k_qmi` stores QMI handle state, QRTR address, event workqueue/list/lock, CE config, target memory chunks, target capabilities, M3/aux memory, service instance ID, and device-memory info.
- `enum ath12k_qmi_event_type` describes driver events such as server arrive/exit, memory request, firmware memory ready, firmware ready, recovery, power, and host capability.
- `struct target_mem_chunk`, `struct target_info`, `struct m3_mem_region`, and `struct dev_mem_info` capture firmware memory and target identity.
- QMI structs such as `qmi_wlanfw_host_cap_req_msg_v01`, `qmi_wlanfw_cap_resp_msg_v01`, `qmi_wlanfw_bdf_download_req_msg_v01`, `qmi_wlanfw_wlan_cfg_req_msg_v01`, and related responses encode the firmware protocol.
- Public functions include QMI service init/deinit, resource free, firmware start/stop, host-cap trigger, firmware-memory response, target-cap request, BDF load, MLO memory reset, and M3 info send.

## Control Flow

The header supports a staged firmware bring-up: initialize QMI service, register for indications, advertise host capability, satisfy target memory requests, download firmware-side assets, send mode/config requests, and respond to ready/exit events. Structures contain explicit `_valid` fields matching QMI optional TLVs, so callers populate only fields supported by hardware/firmware.

## Dependencies

- Linux mutex and Qualcomm QMI APIs.
- ath12k core/hardware types by forward declaration.
- Firmware and QMI limits such as service IDs, max memory segment count, max data chunk size, build-ID lengths, and MLO chip/link counts.
- CE pipe and service-to-pipe structures referenced by `struct ath12k_qmi_ce_cfg`.

## Integration Points

- Bus code fills CE/QMI service-instance configuration before QMI service startup.
- Core firmware lifecycle calls firmware start/stop and deinit/free-resource helpers.
- MLO code uses host-cap structures and MLO global memory region types.
- Board/regdb/calibration download uses file and BDF type enums.
- Coredump and memory-management paths use target memory type enums and chunk metadata.

## Risks

- QMI struct layout is protocol ABI. Field type, length, and `_valid` mistakes can break firmware communication.
- Max constants bound allocation and decoding. Raising firmware limits without updating arrays and element-info descriptors risks overflow or dropped data.
- Event enum values drive the workqueue switch in `qmi.c`; adding events requires implementation there.
- Shared MLO limits are fixed at three chips and two links per chip in this protocol version.

## Test/Build Signals

- Build signal: all QMI structs have matching element-info declarations in `qmi.c` and fit the declared max message lengths.
- Runtime signal: QMI transactions for host capability, target capability, memory response, BDF download, M3/aux info, WLAN config, and mode requests receive success responses.
- Compatibility signal: older firmware paths still work through optional fields and legacy file fallbacks.
