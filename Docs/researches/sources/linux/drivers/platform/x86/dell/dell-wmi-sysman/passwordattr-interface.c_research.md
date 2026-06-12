# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/passwordattr-interface.c

## Purpose
This file implements the WMI method call used to set Dell BIOS Admin or System passwords.

## Important APIs/data structures
`set_new_password()` is the public setter. It builds a firmware buffer containing a security area, password type string, current password string, and new password string. The local WMI driver stores the password interface device in `wmi_priv.password_attr_wdev`.

## Control flow
Probe records the WMI device pointer under the global sysman mutex. `set_new_password()` validates the password type, selects the corresponding staged current password buffer, calculates all component sizes, populates UTF-16 strings, invokes firmware method 1 through `call_password_interface()`, and on success copies the new password into the staged current password buffer. The call helper emits a class-device uevent so user space can refresh password state.

## Dependencies
It depends on shared sysman buffer helpers, WMI method evaluation, `map_wmi_error()`, and the class device created by `sysman.c`.

## Integration points
`passobj-attributes.c` calls `set_new_password()` from the `new_password` sysfs store. `sysman_init()` registers this WMI driver before exposing authentication sysfs files.

## Risks
Only `"Admin"` and `"System"` are accepted. Password contents are plaintext in kernel memory. Firmware may reject the operation if admin password setup or authentication state is not correct.

## Test/build signals
Runtime signals are successful binding to `DELL_WMI_BIOS_PASSWORD_INTERFACE_GUID`, non-NULL `wmi_priv.password_attr_wdev`, and expected errno mapping for invalid password, missing admin password, or success.
