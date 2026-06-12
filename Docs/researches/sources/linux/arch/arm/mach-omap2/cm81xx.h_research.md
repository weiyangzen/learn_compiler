# Research: sources/linux/arch/arm/mach-omap2/cm81xx.h

## Purpose
This header defines TI81xx CM module and clockdomain register offsets. It is a compact layout description used by TI81xx clockdomain data files.

## Important APIs/Data Structures
The interface is entirely a set of macros: common module offsets like `TI81XX_CM_ALWON_MOD`, TI816x-only module offsets like `TI816X_CM_IVAHD0_MOD`, and clockdomain offsets such as `TI81XX_CM_ALWON_L3_FAST_CLKDM` and `TI816X_CM_DEFAULT_SATA_CLKDM`.

## Control Flow
There is no executable flow. The file is used as an offset catalog.

## Dependencies
It is standalone except for the preprocessor and is typically consumed by `clockdomains81xx_data.c`.

## Integration Points
`clockdomains81xx_data.c` maps these offsets into `struct clockdomain` objects. TI81xx initialization relies on the values matching the CM layout used by the `am33xx_clkdm_operations` backend.

## Risks
A wrong module or clockdomain offset would make TI81xx clockdomain objects point at the wrong registers. Because the file is compact and offset-only, review errors are easy to miss.

## Test/Build Signals
There are no file-local tests. The build signal is successful compilation of TI81xx clockdomain definitions. Runtime validation comes from correct TI81xx clockdomain registration and idle behavior.
