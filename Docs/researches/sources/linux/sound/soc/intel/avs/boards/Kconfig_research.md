# Research: sources/linux/sound/soc/intel/avs/boards/Kconfig

## Purpose
Defines the user-visible Kconfig menu for AVS machine drivers and the compatibility option for legacy card names.

## Important APIs/data structures
The main symbols are `SND_SOC_INTEL_AVS_CARDNAME_OBSOLETE` and one `SND_SOC_INTEL_AVS_MACH_*` tristate per board driver. Each board symbol selects its codec dependency, for example `SND_SOC_RT5682_I2C`, `SND_SOC_DMIC`, `SND_SOC_HDA`, or `SND_HWDEP` for probe support.

## Control flow
The file is declarative: enabling `SND_SOC_INTEL_AVS` exposes the menu, then individual tristates control which machine-driver objects are compiled or built as modules. Dependency clauses gate I2C/LPSS-based codecs and debugfs-only probe support.

## Dependencies
Depends on the parent AVS driver symbol, codec driver symbols, I2C, X86 for ES8336, `MFD_INTEL_LPSS` or `COMPILE_TEST`, and `DEBUG_FS` for probe capture.

## Integration points
The symbols map directly to `boards/Makefile` object inclusion and indirectly to `board_selection.c` platform-device names. If a board can be selected at runtime but its Kconfig symbol is disabled, the platform device will not bind to a machine driver.

## Risks
Incorrect dependencies can produce link failures or devices that enumerate but never bind. The obsolete card-name option affects userspace UCM compatibility and should be treated as an ABI compatibility knob rather than a cosmetic setting.

## Test/build signals
Build signals are Kconfig dependency resolution and module/object creation from `boards/Makefile`. Runtime validation requires checking that selected boards register cards with expected names and that codec drivers are present.
