# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_common_data.c

## Purpose
Provides shared sysconfig bitfield descriptions and a small set of common display attributes reused by multiple OMAP hwmod data files. It centralizes register-layout knowledge so SoC-specific hwmod tables do not duplicate it.

## Important APIs/Data Structures
- `struct sysc_regbits omap_hwmod_sysc_type1`, `type2`, and `type3` describe common SYSCONFIG layouts for older OMAP2/3 IP, newer OMAP4 IP, and AM33xx-style blocks.
- Additional `sysc_regbits` instances specialize SmartReflex, SHA/M, AES, McASP, and USB host FS layouts.
- `struct omap_dss_dispc_dev_attr omap2_3_dss_dispc_dev_attr` carries display-subsystem capabilities.

## Control Flow
- There is no executable control flow; the file is purely a set of exported static initializers.
- Other hwmod data files reference these objects by address when filling `omap_hwmod_class_sysconfig` or device-attribute fields.

## Dependencies
- Uses `linux/platform_data/ti-sysc.h` bit definitions and `omap_hwmod.h` data types.
- Declared objects are exported through `omap_hwmod_common_data.h`.

## Integration Points
- Referenced by shared IP-block definitions in `omap_hwmod_common_ipblock_data.c`.
- Also consumed by SoC-specific hwmod tables such as `omap_hwmod_81xx_data.c` and other mach-omap2 hwmod data sources.

## Risks
- A wrong shift definition affects every consumer of that register layout, so mistakes propagate broadly.
- Because these are shared descriptors, SoC-specific quirks that look similar but are not identical can be accidentally forced into the wrong template.

## Test/Build Signals
- Build signal is straightforward compilation and successful linking of downstream hwmod tables.
- Runtime signal is correct reset/idle behavior of modules that use these sysconfig layouts.
- No direct tests exist; failures surface as broken module reset, idle-state programming, or mismatched `ti-sysc` behavior.
