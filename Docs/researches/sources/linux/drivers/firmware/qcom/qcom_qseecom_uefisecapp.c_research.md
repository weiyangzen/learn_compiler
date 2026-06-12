# Research: sources/linux/drivers/firmware/qcom/qcom_qseecom_uefisecapp.c

## Purpose
This file implements an auxiliary client driver for Qualcomm's `qcom.tz.uefisecapp` secure application. It exposes EFI variable operations on systems where firmware stores variables behind the Secure Execution Environment instead of direct EFI runtime services.

## Important APIs/Data Structures
The file defines packed QSEE request/response structures for get, set, enumerate, and query-variable-info commands. `struct qcuefi_client` holds the `qseecom_client`, an `efivars` registration, and a TZMem pool. The public-facing operation table is `qcom_efivar_ops`, implementing `get_variable`, `set_variable`, `get_next_variable`, and `query_variable_info`.

## Control Flow
Probe allocates a client, creates a TZMem pool, stores driver data, installs a singleton global reference, and registers efivar operations. Each efivar operation acquires the singleton under `__qcuefi_lock`, builds a command buffer in TZMem, aligns request and response regions with helper macros, copies UTF-16 names, GUIDs, and payloads into the request, sends it through `qcom_qseecom_app_send()`, validates response command IDs, lengths, offsets, sizes, and secure-app status, then converts the returned status to EFI status.

## Dependencies
The driver depends on EFI variable infrastructure, auxiliary bus matching, UCS-2 helpers, QSEECOM app-send helpers, and TZMem allocation. It inherits machine allowlisting and QSEECOM interface probing from `qcom_scm.c` and `qcom_qseecom.c`.

## Integration Points
The auxiliary device name `qcom_qseecom.uefisecapp` binds this driver to QSEECOM discovery. `efivars_register()` makes the secure app the backend for kernel EFI variable consumers and user-space efivarfs. TZMem supplies physically shareable buffers expected by TrustZone.

## Risks
The secure app is strict about contiguous and aligned request/response layout, so small alignment regressions can cause missing responses or device crashes. The singleton design allows only one active client. All response offsets and lengths are firmware-controlled and must remain carefully validated. Error translation preserves QSEE status category/code but assumes the secure app uses EFI-compatible status encoding.

## Test/Build Signals
Build requires QSEECOM and EFI. Runtime signals include auxiliary probe success, `efivars_register()` success, readable efivarfs entries, correct `EFI_BUFFER_TOO_SMALL` behavior for two-step reads, and successful variable enumeration. Secure-app failures surface as `EFI_DEVICE_ERROR`, converted EFI status values, or debug logs containing uefisecapp status codes.
