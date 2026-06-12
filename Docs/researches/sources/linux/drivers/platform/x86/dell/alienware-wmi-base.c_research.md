# Research: sources/linux/drivers/platform/x86/dell/alienware-wmi-base.c

## Purpose
`alienware-wmi-base.c` is the common Alienware WMI module core. It selects legacy versus WMAX WMI support, owns shared DMI quirks, provides a common WMI method helper, and creates the platform device exposing AlienFX LED brightness and RGB zone sysfs attributes.

## Important APIs/Data Structures
Global `alienfx` points to `struct alienfx_quirks`, describing zone count and WMAX feature flags for HDMI mux, amplifier, and deep sleep. `alienware_interface` records `LEGACY` or `WMAX`. `alienware_wmi_command()` wraps `wmidev_evaluate_method()` and optional integer output parsing. `struct alienfx_priv` stores LED class state, RGB colors, and lighting-control state. `struct alienfx_platdata` supplies the WMI device and backend operations from legacy or WMAX subdrivers.

## Control Flow
`alienware_wmi_init()` runs DMI quirk matching, defaults to a conservative unknown quirk, registers the common platform driver, then chooses WMAX if `WMAX_CONTROL_GUID` exists, otherwise legacy. Backend probe calls `alienware_alienfx_setup()`, which registers a platform device carrying backend ops. `alienfx_probe()` initializes `alienware::global_brightness`; sysfs RGB zone stores parse hex RGB input and call the backend `upd_led`, while LED brightness changes call `upd_brightness`.

## Dependencies
The file depends on DMI, ACPI/WMI, platform devices, LED class, sysfs attribute groups, and the optional WMAX group macros from `alienware-wmi.h`.

## Integration Points
It integrates with `alienware-wmi-legacy.c` and `alienware-wmi-wmax.c` via `alienware_alienfx_setup()` and `alienware_wmi_command()`. Userspace sees LED class brightness plus `rgb_zones` sysfs files, with WMAX-only groups included when compiled.

## Risks
The global `alienfx` and `alienware_interface` assume one active interface selection for the module. RGB parsing repacks masked integer bytes and may not match intuitive 24-bit RGB ordering. Zone visibility depends on `alienfx->num_zones` and a fixed four-zone array. The local source contains an apparent duplicate `char *buf)` in `zone02_show()`, which is a compile-time risk.

## Test/Build Signals
Build requires WMI and LED class support. Test by compiling legacy-only, WMAX-only, and both-enabled configurations; then validate module load on systems exposing the relevant GUIDs, LED registration, visible zone count, and WMI method error handling.
