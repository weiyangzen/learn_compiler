# Research: sources/linux/drivers/video/fbdev/sis/vstruct.h

## Purpose
`vstruct.h` defines the shared data structures used by the SiS universal mode-switching backend and the fbdev driver. It describes timing table row formats, panel/TV/LVDS register tables, special custom timing IDs, and the large `struct SiS_Private` state block passed between `sis_main.c` and low-level mode-setting routines.

## Important APIs and Data Structures
- Small table row structures describe firmware/backend timing data: `SiS_PanelDelayTbl`, `SiS_LCDData`, `SiS_TVData`, `SiS_LVDSData`, `SiS_LVDSDes`, `SiS_LVDSCRT1Data`, `SiS_CHTVRegData`, `SiS_Part2PortTbl`, `SiS_CRT1Table`, `SiS_MCLKData`, `SiS_VCLKData`, `SiS_VBVCLKData`, `SiS_StResInfo_S`, and `SiS_ModeResInfo_S`.
- Mode-table structures include `SiS_St` for standard modes, `SiS_VBMode` for video bridge mode metadata, `SiS_StandTable_S` for standard VGA register programming, `SiS_Ext` for extended mode IDs, and `SiS_Ext2` for refresh/timing references.
- `CUT_*` constants define stable special timing IDs used by `sis_main.h` custom timing records and stored in `SiS_Private.SiS_CustomT`.
- `struct SiS_Private` is the central backend state. It carries chip identity, ROM pointers and ROM policy, video memory and I/O addresses, register port bases, bridge/interface flags, OEM/custom timing options, panel scaler options, PDC/PDCA/EMI values, current mode fields, DDC state, table pointers, LVDS/TV table pointers, custom-mode timing fields, backup register state, panel scaler/centering settings, and custom panel timing data.

## Control Flow
- This header has no executable control flow; it defines the state layout that mode-setting code reads and mutates.
- `sis_main.c` initializes `SiS_Pr` fields during PCI probe: chip type/revision, ROM base and `UseROM`, video memory address/size, I/O base, panel scaler, custom timing, LVDS horizontal location, PDC/PDCA, bridge flags, DDC quirks, and current mode state.
- During mode changes, `sis_main.c` passes `&ivideo->SiS_Pr` into backend routines. Those routines use the table pointers and scalar fields here to select timings, program registers, read DDC, set LCD/TV data, and return derived state.
- POST, detection, and blanking paths also use this structure to coordinate BIOS data, panel state, bridge capabilities, and register backup/restore behavior.

## Dependencies
- Includes `vgatypes.h` for `SISIOADDRESS`, `SISIOMEMTYPE`, and chip-related foundational types.
- Uses the C `bool` type as provided by the kernel include context.
- The many `const struct ... *` table pointers depend on data definitions from the SiS mode-setting tables included elsewhere in the driver.
- Address fields and I/O-memory pointers rely on Linux kernel I/O access conventions and the `__iomem` annotation supplied through `SISIOMEMTYPE`.

## Integration Points
- `sis_main.c` embeds `struct SiS_Private` inside each `struct sis_video_info` and sets `SiS_Pr.ivideo` back to the owning fbdev state so callback helpers can recover the card context.
- Shared backend calls such as register initialization, mode setting, DDC handling, LCD/TV mode ID lookup, and timing conversion all take or use `struct SiS_Private`.
- `sis_main.h` includes this header to use `CUT_*` constants in default parameters and custom timing tables.
- The structure’s table pointers connect runtime chip/bridge detection to static mode, clock, LCD, TV, LVDS, Chrontel, and bridge register tables.
- Custom LCD panel data fields allow backend code to carry EDID/preferred timing information and custom panel timing variants across mode calculations.

## Risks
- `struct SiS_Private` is a large cross-module contract. Field reordering, type changes, or semantic changes can silently break low-level mode code that expects exact meanings.
- Many fields are mutable hardware state or cached register values; stale initialization can lead to incorrect bridge detection, invalid panel timings, wrong PDC/EMI programming, or broken DDC access.
- The `CUT_*` comment says the values must never change for sisfb compatibility; changing them would break option names, custom timing table meanings, and user ABI expectations.
- Table pointers are not self-describing. A wrong pointer selection can pair the correct mode with the wrong timing/register table.
- Several arrays in custom panel data have fixed length seven; backend users must stay within those bounds.
- `ChipType` is stored as `unsigned char`, so chip identifiers from `vgatypes.h` must remain representable.

## Test/Build Signals
- The main build signal is successful compilation of all mode-setting and fbdev files that share `struct SiS_Private`; missing fields or incompatible types would produce compile errors quickly.
- Runtime signals include correct probe logs for ROM usage, bridge type, LCD dimensions, PDC/EMI detection, DDC results, and successful mode setting through `SiSSetMode()`.
- Because this is a structure contract, meaningful validation requires exercising mode switches across CRT1, LCD, TV, VGA2, LVDS, Chrontel, SiS bridge, custom timing, and no-ROM paths.
- No standalone tests are present in this header.
