# Research: sources/linux/arch/arm/mach-omap2/cm44xx.h

## Purpose
This header provides OMAP4-common CM register-offset definitions and the OMAP4 CM backend init prototype shared between CM1 and CM2 handling.

## Important APIs/Data Structures
The important macros are `OMAP4_CM_CLKSTCTRL` and `OMAP4_CM_STATICDEP`, which describe the common layout of clockdomain control and dependency registers across OMAP4-style CM blocks. The important API declaration is `omap4_cm_init(const struct omap_prcm_init_data *data)`.

## Control Flow
There is no executable flow here. The header supplies shared offsets and the backend init prototype used by `cm_common.c`.

## Dependencies
It includes `prcm-common.h` and `cm.h`. `cminst44xx.c` is the main implementation consumer.

## Integration Points
Clockdomain data and OMAP4-style backends depend on the common `CLKSTCTRL` and `STATICDEP` offsets when building generic logic that works across CM1, CM2, AM43xx, OMAP5, and DRA7-like designs.

## Risks
The file is small but central. If these common offsets are wrong, both module state and dependency handling break across several SoC families.

## Test/Build Signals
Build success of `cminst44xx.c` and its consumers is the immediate signal. Runtime confidence comes from correct OMAP4-style dependency and clockdomain control behavior.
