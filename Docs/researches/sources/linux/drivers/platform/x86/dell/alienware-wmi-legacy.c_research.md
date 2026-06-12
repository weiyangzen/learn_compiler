# Research: sources/linux/drivers/platform/x86/dell/alienware-wmi-legacy.c

## Purpose
`alienware-wmi-legacy.c` implements the legacy Alienware WMI backend for AlienFX zone control. It supplies backend operations to the common Alienware platform layer for older devices using `LEGACY_CONTROL_GUID` and `LEGACY_POWER_CONTROL_GUID`.

## Important APIs/Data Structures
`struct legacy_led_args` is the packed WMI input payload containing `struct color_platform`, brightness, and state. The backend provides `legacy_wmi_update_led()` and `legacy_wmi_update_brightness()` through `struct alienfx_ops`. Its WMI device table matches `LEGACY_CONTROL_GUID`.

## Control Flow
When the WMI core probes a matching legacy device, `legacy_wmi_probe()` builds `alienfx_platdata` and calls `alienware_alienfx_setup()`. LED-zone writes from the common platform layer call `legacy_wmi_update_led()`, which builds the packed argument from current color, brightness, and lighting state. Brightness changes are implemented by updating zone 0. Module init and exit simply register and unregister the WMI driver.

## Dependencies
This backend depends on the common Alienware header and base module. It uses the WMI subsystem directly for the legacy power-control GUID path and `alienware_wmi_command()` for normal legacy zone calls.

## Integration Points
It is linked into the `alienware-wmi` aggregate module when `CONFIG_ALIENWARE_WMI_LEGACY` is enabled. Its only outward integration point is `alienware_legacy_wmi_init()`/`alienware_legacy_wmi_exit()` called by the base module.

## Risks
The branch in `legacy_wmi_update_led()` initializes `state` to zero and then checks `state != LEGACY_RUNNING`, so the `LEGACY_POWER_CONTROL_GUID` path is always used before the fallback command path can be reached. If that is not intentional, normal color updates may not use the expected WMI method. Brightness updates affect only location 0, so behavior on multi-zone systems depends on firmware semantics.

## Test/Build Signals
Compile with `CONFIG_ALIENWARE_WMI_LEGACY=y` and without WMAX to verify header stubs and object inclusion. Runtime testing needs a system exposing `LEGACY_CONTROL_GUID`; useful checks are WMI probe, zone writes, global brightness writes, and suspend/boot/running lighting-control state transitions.
