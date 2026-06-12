# Research: sources/linux/net/qrtr/mhi.c

## Purpose
Implements the MHI transport adapter for QRTR, allowing QRTR packets to move between the core router and external modems exposed through an MHI `IPCR` channel.

## Important APIs/Data Structures
- `struct qrtr_mhi_dev` contains a QRTR endpoint, MHI device pointer, and Linux device pointer.
- `qcom_mhi_qrtr_send()` is the QRTR endpoint transmit callback that linearizes skb data and queues it to MHI.
- `qcom_mhi_qrtr_dl_callback()` receives MHI download completions and posts packets into QRTR.
- `qcom_mhi_qrtr_ul_callback()` releases transmitted skbs and socket references.
- `qcom_mhi_qrtr_probe()` and `qcom_mhi_qrtr_remove()` bind/unbind the MHI channel to a QRTR endpoint.

## Control Flow
Probe allocates device state, sets `ep.xmit`, stores driver data, prepares MHI transfer channels, registers the QRTR endpoint with automatic node id assignment, and queues download buffers. Incoming MHI completions validate reset status, call `qrtr_endpoint_post()` with transferred bytes, then recycle the buffer with `mhi_queue_buf()`. Outgoing QRTR skbs are linearized, optionally hold the owning socket, and are queued with `mhi_queue_skb()`; the upload completion releases the socket and consumes the skb.

Suspend late unprepares transfer channels unless the controller is already in M3. Resume early prepares channels and queues fresh download buffers under the same state check.

## Dependencies
Depends on MHI core APIs, skbuff/socket reference helpers, QRTR endpoint API, device-managed allocation, and module MHI driver registration.

## Integration Points
Registers as an MHI driver for channel `"IPCR"`. It is selected by `CONFIG_QRTR_MHI` and links as `qrtr-mhi.o`. It exports no API; all integration is through MHI callbacks and QRTR endpoint calls.

## Risks
Download buffers are device-managed and recycled indefinitely; queue failure reduces receive capacity and is logged. Outgoing socket references must be balanced in both queue-failure and completion paths. Suspend/resume behavior depends on MHI state interpretation. Invalid QRTR packets are logged but buffers are still recycled.

## Test/Build Signals
Build requires `CONFIG_MHI_BUS` and `CONFIG_QRTR_MHI`. Runtime signals include probe on an `IPCR` channel, successful MHI prepare/unprepare, DL buffer queue/recycle, QRTR endpoint registration/unregistration, upload completion skb release, channel reset handling with `-ENOTCONN`, and suspend/resume transfer recovery.
