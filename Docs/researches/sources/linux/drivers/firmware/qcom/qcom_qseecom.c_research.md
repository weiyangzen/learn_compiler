# Research: sources/linux/drivers/firmware/qcom/qcom_qseecom.c

## Purpose
This file implements the Qualcomm QSEECOM platform driver that discovers supported Secure Execution Environment applications and registers auxiliary client devices for them. In this snapshot, it creates a client for the UEFI secure app when `qcom.tz.uefisecapp` is present.

## Important APIs/Data Structures
`struct qseecom_app_desc` maps a secure app name to an auxiliary device name. `struct qseecom_client` comes from the public QSEECOM header and stores the auxiliary device plus the app ID. Important routines are `qseecom_client_register()`, `qseecom_client_remove()`, `qseecom_client_release()`, and `qcom_qseecom_probe()`.

## Control Flow
Probe iterates over `qcom_qseecom_apps`. For each app descriptor, `qseecom_client_register()` calls `qcom_scm_qseecom_app_get_id()`. `-ENOENT` means the app is absent and is treated as a nonfatal skip. Other errors abort probe. A found app allocates a `qseecom_client`, initializes an auxiliary device with parentage under the QSEECOM platform device, records the app ID, adds the device, and registers a devm cleanup action to delete and uninitialize it.

## Dependencies
The driver depends on the auxiliary bus, platform bus, QSEECOM public structures, and SCM QSEECOM exports from `qcom_scm.c`. It expects the SCM driver to have created the `qcom_qseecom` platform device after firmware interface validation.

## Integration Points
The main integration point is the auxiliary device name `qcom_qseecom.uefisecapp`, which binds to `qcom_qseecom_uefisecapp.c`. SCM is used only for app ID lookup here; actual app messaging is performed by client drivers through QSEECOM helpers.

## Risks
The app list is static, so new secure apps require code changes. A non-`ENOENT` SCM lookup failure aborts the whole QSEECOM device, which can block unrelated future clients. Auxiliary-device lifetime correctness depends on matching `auxiliary_device_init()`, `auxiliary_device_add()`, delete, uninit, and release cleanup paths.

## Test/Build Signals
Build requires `CONFIG_QCOM_QSEECOM` and built-in SCM. Runtime logs should show client setup for found apps. The best functional signal is successful binding of `qcom_qseecom_uefisecapp` and subsequent EFI variable registration on an allowlisted machine.
