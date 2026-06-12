# Research: sources/linux/drivers/video/fbdev/sis/initdef.h

## Purpose
This header is the shared definition catalog for SiS mode initialization. It names chip-family predicates, video bridge types, display-routing flags, TV/LCD mode bits, panel identifiers, timing constants, VCLK table indices, BIOS table offsets, and OEM option flags used by both CRT1 and CRT2 initialization code.

## Important APIs and Data Structures
There are no functions or structs in this file; its important interface is the macro vocabulary. Key groups include chip tests such as `IS_SIS650740660`, bridge masks such as `VB_SIS30xBLV`, output flags such as `SetCRT2ToLCD`, `SetCRT2ToTV`, and `SetCRT2ToLCDA`, mode-type and mode-flag values such as `ModeVGA`, `Mode32Bpp`, `DoubleScanMode`, and `InterlaceMode`, and TV mode flags such as `TVSetPAL`, `TVSetYPbPr525p`, and `TVAspect169`.

Panel and resolution identity is handled through `Panel300_*`, `Panel310_*`, `Panel661_*`, unified `Panel_*` values, and `SIS_RI_*` mode-resolution indices. Hardware timing and BIOS layout constants include `NTSCHT`, `PALVT`, `VCLK*_300`, `VCLK*_315`, `TVCLKBASE_*`, `BIOSIDCodeAddr`, `OEMTVPtrAddr`, `VBModeStructSize`, and old 315-series ROM offsets.

## Control Flow
This file has no executable control flow. It controls behavior by giving the initialization code a common decision language: chip predicates choose code paths, bridge masks gate feature support, `VBInfo` and `TVMode` bits determine output routing, panel constants map firmware values to internal LCD handling, and BIOS offsets steer parsing of ROM data tables.

## Dependencies
Most chip predicates assume a local variable named `SiS_Pr` pointing to `struct SiS_Private`, and several definitions assume chip constants and system flags from the surrounding SiS headers. The `SISGETROMW(x)` macro assumes an in-scope `ROMAddr` byte pointer. These are implicit dependencies rather than explicit includes.

## Integration Points
`initdef.h` is included by `init301.h` and `initextlfb.c`, and is normally shared with the generic SiS initialization sources. It is the integration contract between BIOS parsing, mode-table lookup, panel detection, TV standard selection, bridge feature filtering, and register programming. Comments note that some GPIO-related CRT2 TV definitions must stay aligned with other SiS VGA code.

## Risks
Because this file is pure constants, semantic drift is the primary risk. Overlapping bit values are intentional in several contexts, such as `SetDispDevSwitch` sharing a value with `SetCRT2ToYPbPr525750`, so using a flag outside its intended register or state field can cause wrong routing. Predicate macros depend on variable names, which makes refactoring fragile. BIOS offsets and table sizes are hard-coded; changing them without synchronized parser changes can corrupt timing or OEM data reads.

## Test and Build Signals
Build signals include clean compilation of all SiS initialization units for 300, 315, and later chip families. Runtime signals include correct detection of bridge type, TV standard, YPbPr aspect, panel resolution, LCD scaling behavior, and BIOS table parsing across machines with and without OEM ROM data.
