# Research: sources/linux/drivers/platform/x86/dell/alienware-wmi.h

## Purpose
`alienware-wmi.h` is the private interface shared by the Alienware WMI base, legacy backend, and WMAX backend. It defines GUIDs, common state structures, backend operation contracts, and conditional init/exit declarations.

## Important APIs/Data Structures
The header defines `LEGACY_CONTROL_GUID`, `LEGACY_POWER_CONTROL_GUID`, and `WMAX_CONTROL_GUID`. `enum INTERFACE_FLAGS`, `enum LEGACY_CONTROL_STATES`, and `enum WMAX_CONTROL_STATES` encode backend selection and lighting states. `struct alienfx_quirks` describes supported LED zones and optional WMAX features. `struct color_platform`, `struct alienfx_priv`, `struct alienfx_ops`, and `struct alienfx_platdata` form the common LED platform interface. Public internal functions are `alienware_wmi_command()` and `alienware_alienfx_setup()`.

## Control Flow
The header itself has no runtime flow, but its conditional blocks define whether legacy and WMAX init/exit functions are real functions or `-ENODEV` stubs. When WMAX is enabled it also exposes WMAX-specific attribute groups through `WMAX_DEV_GROUPS`, allowing the base platform driver to attach optional sysfs groups at compile time.

## Dependencies
It includes LED class, platform-device, and WMI headers. It depends on Kconfig symbols `CONFIG_ALIENWARE_WMI_LEGACY` and `CONFIG_ALIENWARE_WMI_WMAX` for conditional declarations.

## Integration Points
All three Alienware implementation files include this header. It is the contract that lets backend probes register common AlienFX platform devices without the base needing to know backend-specific WMI payload details.

## Risks
Because this is a private header, ABI risk is low, but compile-time risk is high if Kconfig and Makefile object inclusion diverge from the conditional declarations. `extern` globals (`alienware_interface`, `alienfx`) couple all backends to one module-wide state.

## Test/Build Signals
Build matrix checks should cover legacy disabled, WMAX disabled, both enabled, and both disabled under the parent module. The expected signal is clean compilation with stub fallback paths and correct inclusion of WMAX sysfs groups only when available.
