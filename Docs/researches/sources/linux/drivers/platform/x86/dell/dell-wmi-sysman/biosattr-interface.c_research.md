# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/biosattr-interface.c

## Purpose
This file implements calls that set BIOS attributes or reset BIOS defaults through Dell's BIOS attributes WMI interface GUID.

## Important APIs/data structures
`call_biosattributes_interface()` wraps `wmidev_evaluate_method()` for set methods. Public functions `set_attribute()` and `set_bios_defaults()` build firmware input buffers using shared security and UTF-16 string helpers. The local WMI driver records the matched `bios_attr_wdev` in global `wmi_priv`.

## Control flow
Interface probe stores the WMI device pointer under lock. `set_attribute()` locks `wmi_priv`, builds security, attribute-name, and attribute-value buffers, then calls method `SETATTRIBUTE_METHOD_ID`. `set_bios_defaults()` builds a security area plus reset type byte and calls `SETBIOSDEFAULTS_METHOD_ID`. Successful or attempted firmware calls mark `pending_changes` and emit a class-device uevent so user space can re-check reboot state.

## Dependencies
It depends on `dell-wmi-sysman.h`, WMI method evaluation, shared buffer builders in `sysman.c`, and `map_wmi_error()`.

## Integration points
Per-attribute sysfs store callbacks call `set_attribute()`, and the top-level `reset_bios` sysfs file calls `set_bios_defaults()`. `sysman_init()` registers this interface before creating user-visible attributes.

## Risks
The firmware security area currently uses plaintext admin password content from `wmi_priv`. Calls fail if no BIOS WMI device has probed, if UTF-16 conversion fails, or if firmware returns access-denied/not-supported for password conditions.

## Test/build signals
Runtime signals include successful WMI driver registration for `DELL_WMI_BIOS_ATTRIBUTES_INTERFACE_GUID`, non-NULL `wmi_priv.bios_attr_wdev`, working writes to `current_value`, and `pending_reboot` changing after set/default operations.
