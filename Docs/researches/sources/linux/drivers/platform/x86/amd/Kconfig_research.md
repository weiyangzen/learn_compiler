# Research: sources/linux/drivers/platform/x86/amd/Kconfig

## Purpose
This Kconfig file is the AMD platform/x86 feature menu. It includes submenus for HSMP, PMF, PMC, and HFI, and declares top-level AMD platform drivers that are built directly from `drivers/platform/x86/amd`.

## Important APIs/Data Structures
The relevant symbols are `AMD_3D_VCACHE`, `AMD_WBRF`, and `AMD_ISP_PLATFORM`, plus sourced child Kconfig files. Dependencies encode required kernel facilities: x86_64 and ACPI for 3D V-Cache, ACPI for WBRF, and I2C plus x86_64 plus ACPI for ISP4.

## Control Flow
Kconfig has declarative control flow: it sources child menus first, then exposes selectable symbols and their help text. Selecting a symbol drives object inclusion in the adjacent Makefile.

## Dependencies
The file depends on the kernel Kconfig language and on sub-Kconfig paths existing under `amd/hsmp`, `amd/pmf`, `amd/pmc`, and `amd/hfi`.

## Integration Points
It integrates platform feature configuration with build targets in `amd/Makefile`, module names, and user-visible kernel configuration menus.

## Risks
Incorrect dependencies can expose drivers on unsupported builds or hide them when dependencies are sufficient. The `AMD_WBRF` bool has no Makefile subdirectory, so the matching `wbrf.o` target must remain present in the top-level AMD Makefile.

## Test/Build Signals
Signals are Kconfig resolution tests such as `olddefconfig`, menu visibility, and allmodconfig/allnoconfig builds confirming that selected symbols map to existing objects.
