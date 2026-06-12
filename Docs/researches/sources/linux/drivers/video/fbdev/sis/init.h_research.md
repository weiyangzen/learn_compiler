# Research: sources/linux/drivers/video/fbdev/sis/init.h

## Purpose

`init.h` is the common data catalog for the SiS framebuffer driver's CRT1 initialization code. Despite the comment saying "Data and prototypes for init.c", this snapshot is dominated by `static const` mode, palette, VGA-standard, TV, LCD, LVDS, Chrontel, and CRT1-on-LVDS timing tables rather than function prototypes.

The header is included by `init.c`, which assigns these arrays into `struct SiS_Private` and consumes them during mode lookup, register programming, DAC loading, and panel/TV timing setup.

## Important APIs/Data Structures

- `ModeIndex_*` arrays map a resolution to four internal mode numbers, keyed by the depth index used by the mode-ID helpers. Some variants are chip-family or panel-specific, such as `ModeIndex_300_1280x768`, `ModeIndex_310_1280x768`, `ModeIndex_320x240_FSTN`, and over-1600 modes.
- `SiS_MDA_DAC`, `SiS_CGA_DAC`, `SiS_EGA_DAC`, and `SiS_VGA_DAC` provide palette source data for `SiS_LoadDAC()`.
- `SiS_SModeIDTable` maps legacy VGA mode IDs to standard mode flags, table indices, and resolution indices, with `0xff` as the sentinel.
- `SiS_StResInfo` and `SiS_ModeResInfo` describe standard and extended resolution geometry and character-cell/pitch-related units.
- `SiS_StandTable` contains standard VGA register programming blocks: sequencer bytes, misc output byte, CRTC bytes, attribute bytes, and graphics-controller bytes. `init.c` selects entries through `SiS_GetModePtr()`.
- `SiS_SoftSetting` and `SiS_OutputSelect` are small bridge configuration constants assigned by pointer in `InitCommonPointer()`.
- `SiS_NTSCTiming`, `SiS_PALTiming`, `SiS_HiTV*Timing`, and `SiS_HiTVGroup3*` arrays supply TV timing bytes for bridge programming.
- `SiS_TVData`, `SiS_LCDData`, `SiS_LVDSData`, and `SiS_LVDSCRT1Data` tables cover TV standards, LCD panels, LVDS modes, Chrontel outputs, and CRT1 timing while driving LVDS-style panels.

## Control Flow

The header itself has no executable control flow beyond preprocessor guards and conditional inclusion of `SiS_StandTable`. Its data participates in the runtime path after `init.c` calls `SiSInitPtr()`: `InitCommonPointer()` installs common table addresses into `SiS_Private`, then family-specific pointer initialization installs chip-family tables from `300vtbl.h` or `310vtbl.h`.

During a mode set, `init.c` uses the `ModeIndex_*` arrays to translate requested geometry to internal mode numbers, searches `SiS_SModeIDTable` or the chip-family extended table, selects a standard register block from `SiS_StandTable`, writes DAC data from the palette arrays, and uses the TV/LCD/LVDS tables indirectly through bridge setup routines and `SiS_Private` table pointers.

## Dependencies

`init.h` includes `initdef.h`, `vgatypes.h`, `vstruct.h`, Linux `types.h`, `asm/io.h`, Linux `fb.h`, `sis.h`, and `video/sisfb.h`. The structure types used by the tables, such as `struct SiS_St`, `struct SiS_StResInfo_S`, `struct SiS_ModeResInfo_S`, `struct SiS_StandTable_S`, `struct SiS_TVData`, `struct SiS_LCDData`, `struct SiS_LVDSData`, and `struct SiS_LVDSCRT1Data`, must be defined by those included headers.

The constants referenced in comments and table selection, including panel IDs, mode flags, bridge flags, and chip-family conditionals, are supplied outside this file. The data is compiled into each translation unit that includes the header because it is declared `static const`.

## Integration Points

The primary integration point is `init.c`; it consumes these tables directly and exposes behavior through its mode-setting and helper functions. The table pointer fields in `struct SiS_Private` are the handoff mechanism between this header's static data and the rest of the SiS initialization code.

Bridge and panel integration happens indirectly: once `InitCommonPointer()` stores pointers such as `SiS_NTSCTiming`, `SiS_PALTiming`, `SiS_ExtLCD1400x1050Data`, `SiS_LVDS1024x768Data_1`, and `SiS_LVDSCRT1640x480_1_H`, other initialization code can choose output-specific timing data without referring to this header by name.

The mode-index arrays are integrated with public mode-ID helpers in `init.c`, so any change to an array value changes the mode number returned to higher-level framebuffer code for a given resolution/depth/output combination.

## Risks

- The tables are hardware contracts. A one-byte error can produce bad sync timing, incorrect DAC palette output, blank display, or unstable panel/TV output.
- The four-entry `ModeIndex_*` arrays assume the caller's depth value is a valid index. They do not guard against out-of-range depth indexes.
- Because the data is `static const` in a header, every including translation unit gets its own private copy. That is acceptable for `init.c` but can increase object size or cause accidental divergence if the header is included more broadly.
- Sentinel conventions are implicit. `SiS_SModeIDTable` ends with mode ID `0xff`, while many timing arrays rely on fixed sizes encoded by their structure type and consuming code.
- Several arrays are wrapped in disabled `#if 0` blocks or comments noting family-specific behavior. Re-enabling or reusing those tables needs careful matching to the consuming code's expectations.
- The title comment mentions prototypes, but this file does not provide the public declarations a reader might expect; callers must get declarations elsewhere or rely on compile order.

## Test/Build Signals

Build coverage should verify that `init.h` compiles when included by `init.c` with both `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315` enabled or disabled as intended. Strong build signals include no missing structure definitions, no incompatible initializer warnings, and no array-size mismatches for the register/timing table structure types.

Functional validation should focus on consumers: mode-ID lookup should return expected internal mode numbers for each `ModeIndex_*` table, standard VGA modes should program the expected `SiS_StandTable` entries, and DAC loading should select the intended MDA/CGA/EGA/VGA palette tables. Hardware or register-trace testing is needed for TV, LCD, LVDS, and LVDS-CRT1 timing tables because their correctness is only visible when bridge programming consumes them.
