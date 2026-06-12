# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-fw-isys.c

## Purpose
This file adapts the generic firmware communication layer to the IPU6 input system. It configures ISYS queue topology, starts the ISYS SP, sends stream/proxy commands, receives responses, and provides debug dumping for stream and buffer ABI structures.

## Important APIs/data structures
Public APIs include `ipu6_fw_isys_init()`, `ipu6_fw_isys_close()`, `ipu6_fw_isys_cleanup()`, `ipu6_fw_isys_simple_cmd()`, `ipu6_fw_isys_complex_cmd()`, `ipu6_fw_isys_send_proxy_token()`, `ipu6_fw_isys_get_resp()`, `ipu6_fw_isys_put_resp()`, and debug dump helpers. It uses `struct ipu6_fw_com_cfg`, `struct ipu6_fw_isys_fw_config`, queue token structures, and ISYS firmware ABI structures from `ipu6-fw-isys.h`.

## Control flow
Initialization builds queue config based on platform maximum streams, send queues, SRAM blocks, and device queue size; it partitions SRAM among active message queues, fills proxy/device/message queue descriptors, prepares generic fwcom DMA memory, opens syscom, starts the SP, and polls for READY. Complex commands optionally flush payload cache, acquire a stream send token, fill payload/buffer/send type, and commit the token. Proxy writes use the proxy send queue and poll the proxy receive queue until a matching request ID appears. Close asks syscom to become inactive under `power_lock`, temporarily clears `isys->fwcom`, and retries release until the SP stops. Cleanup force-releases the context.

## Dependencies
It depends on Linux cache flushing, delays, I/O access, spinlocks, local IPU6 bus, generic firmware communication, ISYS state, and platform register headers. It relies on platform data for SP control, DMEM offset, queue limits, and base register mapping.

## Integration points
ISYS streaming code sends stream open/start/capture/stop/close commands through these APIs. ISR/response handling uses `ipu6_fw_isys_get_resp()` and `ipu6_fw_isys_put_resp()`. The generic firmware communication layer provides queue mechanics; platform register definitions provide SP start/readiness control.

## Risks
Queue counts and base queue indexes must stay aligned with firmware ABI. `ipu6_fw_isys_send_proxy_token()` busy-waits with sleeps and treats unexpected IDs as errors. Close temporarily nulls `isys->fwcom`; users must respect `power_lock` to avoid races. A visible source issue in `ipu6_fw_isys_dump_stream_cfg()` duplicates a `dev_dbg()` output line before printing output resolution.

## Test/build signals
Build signals include successful linkage with `ipu6-fw-com` and ISYS platform headers. Runtime signals are ISYS firmware reaching READY, stream commands receiving expected firmware responses, proxy token writes completing, and close/release finishing within retry limits.
