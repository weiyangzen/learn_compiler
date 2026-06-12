# Research: sources/linux/drivers/soc/qcom/wcnss_ctrl.c

## Purpose
Controls Qualcomm WCNSS startup over rpmsg/SMD by requesting firmware version, downloading the WLAN NV binary in fragments, waiting for optional cold-boot completion, and then populating child devices. It also exports a helper for other WCNSS clients to open additional rpmsg endpoints.

## Important APIs/Data Structures
- `struct wcnss_ctrl` stores device, rpmsg endpoint, request and cold-boot completions, acknowledgement status, and async probe work.
- Message headers and payloads are packed: `wcnss_msg_hdr`, `wcnss_version_resp`, `wcnss_download_nv_req`, and `wcnss_download_nv_resp`.
- Message type enum includes version request/response, NV download request/response, calibration-related types, PM config, and CBC completion.
- `qcom_wcnss_open_channel()` is exported for creating named rpmsg endpoints against the WCNSS service.

## Control Flow
`wcnss_ctrl_probe()` allocates state, initializes completions/work, stores drvdata, and schedules `wcnss_async_probe()`. The async worker sends a version request, waits for a response, downloads the NV firmware file (`firmware-name` DT override or default `wlan/prima/WCNSS_qcom_wlan_nv.bin`) in 3072-byte fragments, waits for the download response, optionally waits for cold boot completion, then populates child platform devices from DT.

`wcnss_ctrl_smd_callback()` handles incoming rpmsg packets by type, validates packet sizes for version and NV responses, logs the WCNSS version, records download status, and completes the relevant completion. Removal cancels pending work and depopulates children.

## Dependencies
Depends on rpmsg, firmware loader, OF/platform population, completions, workqueues, flexible-array allocation (`kzalloc_flex`), and the public `linux/soc/qcom/wcnss_ctrl.h` helper interface.

## Integration Points
- OF compatible: `qcom,wcnss`.
- Firmware integration through `/lib/firmware` path from `firmware-name` or the default NVBIN path.
- Child device integration via `of_platform_populate()` after WCNSS boot/NV setup.
- Other WCNSS modules can call `qcom_wcnss_open_channel()` using this driver context.

## Risks
The async worker returns silently on request/version/NV failures, leaving children unpopulated. `wcnss_download_nv()` allocates the firmware request buffer after `request_firmware()`; an allocation failure returns without releasing `fw`, which is a local resource-leak risk. Data pointer arithmetic advances by `NV_FRAGMENT_SIZE` even for a short final fragment, which is harmless after loop exit but easy to misread. Completion reuse depends on strict request serialization.

## Test/Build Signals
Build requires rpmsg and firmware loader support. Runtime signals include version log output, no firmware load errors, successful NV upload acknowledgement, optional cold-boot completion, and child devices appearing after `of_platform_populate()`.
