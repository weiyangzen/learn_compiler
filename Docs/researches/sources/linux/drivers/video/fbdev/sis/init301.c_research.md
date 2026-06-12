# Research: sources/linux/drivers/video/fbdev/sis/init301.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e67ae9331820_0001: lines 1-8163
- chunk_b86792e98664_0002: lines 8164-11379

## Synthesized Findings

### chunk_e67ae9331820_0001 lines 1-8163

# Chunk Research: chunk_e67ae9331820_0001

Source path: `sources/linux/drivers/video/fbdev/sis/init301.c`  
Line range: 1-8163

## Scope

This chunk covers the first 8163 lines of the SiS/XGI CRT2 initialization source. It contains license/header material, bridge-specific constant tables, prototypes for later DDC/OEM helpers, and the first large block of CRT2/LCD/TV/bridge setup logic. The range ends inside `SiS_SetCHTVReg()`, so Chrontel register programming is only partially visible here.

## APIs And Entry Points

Externally visible functions defined in this range include:

- `SiS_UnLockCRT2()` unlocks CRT2 bridge register access, with separate Part1 register bits for pre-315 and 315+ chips and a no-op for `XGI_20`.
- `SiS_GetRatePtr()` chooses a refresh-rate table index for a mode, applying CRT2 output restrictions for LCD, VGA2/RAMDAC, TV, HiVision, YPbPr, and Chrontel/LVDS paths.
- `SiS_DDC2Delay()` implements a register-read busy-wait used throughout bridge/panel timing.
- `SiS_WaitRetrace1()` waits for VGA retrace on the primary status port.
- `SiS_IsDualEdge()` and `SiS_IsVAMode()` expose 315+ LCD/LCDA mode tests based on CR38 and chip revision gates.
- `SiS_SetChrontelGPIO()` configures ACPI GPIO on SiS 630 Chrontel systems.
- `SiS_GetVBInfo()` derives `SiS_Pr->SiS_VBInfo` and `SiS_Pr->SiS_ModeType` from CR30/CR31/CR38, bridge type, mode flags, and CRT2 capability checks.
- `SiS_SetYPbPr()` derives `SiS_Pr->SiS_YPbPr` from bridge output flags and CR38 mode bits.
- `SiS_SetTVMode()` derives `SiS_Pr->SiS_TVMode`, normalizes PAL/NTSC/PAL-M/PAL-N/NTSC-J/overscan/HiVision/YPbPr/aspect flags, and may rewrite `SiS_VBInfo` between HiVision and YPbPr classes.
- `SiS_GetLCDResInfo()` initializes LCD/panel state (`SiS_LCDResInfo`, `SiS_LCDInfo`, panel geometry, panel clock indexes, scaling/pass-through flags, custom panel values).
- `SiS_GetVCLK2Ptr()` selects the CRT2/video-bridge VCLK index for LCD, TV, VGA2, LCDA, LVDS, and Chrontel paths.
- `SiS_GetResInfo()` returns the mode resolution-table index for standard or extended modes.
- `SiS_DisableBridge()` powers down or gates CRT2/video bridge paths and panel/backlight sequencing. Its comment notes it can be called outside a mode-switch context after bridge type detection.

Important static helpers in this range include bridge locking (`SiS_LockCRT2()`), SR11 masking (`SiS_SetRegSR11ANDOR()`), BIOS LCD table lookup (`GetLCDStructPtr661*()`), CRT2 rate filtering (`SiS_AdjustCRT2Rate()`), state save (`SiS_SaveCRT2Info()`), panel delays, retrace waits, bridge presence/status predicates, LCD timing helpers, CRT2 data selection, LVDS descriptor selection, power/EMI/PWD handling, Part1-Part5 register group programming, CRT1 timing modification for slave mode, and CRT2 clock programming.

Several prototypes at lines 366-411 point to definitions outside this chunk or later in the file, including Chrontel helpers, DDC read/write routines, and OEM setting/finalization routines.

## Data Tables And Constants

The top of the chunk defines compile-time behavior flags `SET_EMI`, `SET_PWD`, `COMPAL_HACK`, `COMPAQ_HACK`, and `ASUS_HACK`. These enable special 302LV/ELV EMI/PWD and laptop-specific EMI overrides in the bridge enable path.

Static tables in this range provide hardware programming constants:

- `SiS_YPbPrTable[3][64]` stores Part2 TV timing values for YPbPr modes, including alternate disabled values under `#if 0`.
- `SiS_TVPhase[]` stores four-byte phase words for NTSC, PAL, PAL-M, PAL-N, special 1024, and newer phase variants.
- `SiS_HiTVGroup3_1` and `SiS_HiTVGroup3_2` store Part3 register sets for HD/YPbPr outputs.
- Under `CONFIG_FB_SIS_315`, `SiS_Part2CLVX_1` through `_6` store 301C/302ELV four-tap scaler tables for same-size/upscale/downscale PAL/NTSC/525/750/1080 cases, and `SiS_LCDStruct661[]` provides fallback LCD timing records.
- Under `CONFIG_FB_SIS_300`, `SiS300_TrumpionData` supplies Trumpion LCD controller command blocks.

Most other timing and mode data is accessed through pointers in `struct SiS_Private`, such as mode ID tables, reference index tables, LCD/TV timing tables, panel delay tables, Chrontel VCLK/register tables, and CRT2 Part2 tables.

## Control Flow

The visible initialization flow is table-driven but stateful. The expected caller sequence, inferred from helper dependencies, is:

1. Detect bridge type outside or earlier in the file, then call `SiS_GetVBInfo()` to populate `SiS_VBInfo`, `SiS_ModeType`, and related mode-selection state.
2. For TV-like outputs, call `SiS_SetYPbPr()` and `SiS_SetTVMode()` to normalize TV standard, HiVision/YPbPr mode, aspect, overscan, and clock-divider flags.
3. For LCD/LCDA outputs, call `SiS_GetLCDResInfo()` to derive panel identity, geometry, scaling/pass-through behavior, panel sync, dual-link, VESA timing, LVDS DDA, and panel clock indexes.
4. Use `SiS_GetRatePtr()`, `SiS_GetVCLK2Ptr()`, `SiS_GetCRT2ResInfo()`, `SiS_GetCRT2Ptr()`, `SiS_GetCRT2Data*()`, and `SiS_GetLVDSDesData()` to select mode/timing rows and calculate internal `SiS_Pr` timing fields.
5. Program the bridge by groups: `SiS_SetCRT2ModeRegs()`, `SiS_SetCRT2Offset()`, `SiS_SetCRT2Sync()`, FIFO setup, `SiS_SetGroup1()`, `SiS_SetGroup2()`, `SiS_SetGroup3()`, `SiS_SetGroup4()`, `SiS_SetGroup5()`, and clock programming helpers.
6. Enable or disable the hardware bridge through `SiS_EnableBridge()`/`SiS_DisableBridge()`, which perform panel power/backlight, EMI, PWD, Chrontel, and display on/off sequencing with delays and retrace waits.

The control flow branches heavily on:

- chip family (`ChipType < SIS_315H`, `>= SIS_315H`, `>= SIS_661`, XGI variants),
- configured output (`SetCRT2ToLCD`, `SetCRT2ToLCDA`, `SetCRT2ToTV`, RAMDAC/VGA2, SCART, HiVision, YPbPr),
- bridge capability bits (`VB_SISVB`, `VB_SIS30xBLV`, `VB_SIS30xCLV`, `VB_NoLCD`, `VB_SISLVDS`, `VB_SISTAP4SCALER`, `VB_SISPART4SCALER`, `VB_SISDUALLINK`, `VB_SISEMI`, `VB_SISPWD`),
- panel mode (`DontExpandLCD`, `LCDPass11`, `LCDVESATiming`, `LCDDualLink`, custom panel type),
- mode class (`ModeNo <= 0x13`, extended modes, custom modes, half dot clock, double scan, text/VGA/EGA/bpp classes).

## State Mutated

The chunk writes many fields of `struct SiS_Private`. Key state includes:

- Mode/output flags: `SiS_SetFlag`, `SiS_VBInfo`, `SiS_TVMode`, `SiS_YPbPr`, `SiS_ModeType`.
- LCD/panel identity and geometry: `SiS_LCDResInfo`, `SiS_LCDTypeInfo`, `SiS_LCDInfo`, `PanelXRes`, `PanelYRes`, `PanelHT`, `PanelVT`, `PanelHRS/HRE`, `PanelVRS/VRE`, `PanelVCLKIdx300`, `PanelVCLKIdx315`, `Alternate1600x1200`, `SiS_NeedRomModeData`.
- Timing fields consumed by register programming: `SiS_VGAHDE`, `SiS_VGAVDE`, `SiS_HDE`, `SiS_VDE`, `SiS_VGAHT`, `SiS_VGAVT`, `SiS_HT`, `SiS_VT`, `SiS_RVBHCMAX`, `SiS_RVBHCFACT`, `SiS_RVBHRS`, `SiS_RVBHRS2`, TV coefficients, `SiS_LCDHDES`, `SiS_LCDVDES`.
- Custom CRTC scratch fields: `CHTotal`, `CHDisplay`, `CHBlankStart`, `CHBlankEnd`, `CHSyncStart`, `CHSyncEnd`, `CVTotal`, `CVDisplay`, `CVBlankStart`, `CVBlankEnd`, `CVSyncStart`, `CVSyncEnd`, `CCRT1CRTC`.
- EMI/PWD state on 315 LVDS bridges: `EMI_30..EMI_33`, `HaveEMI`, `HaveEMILCD`, `OverruleEMI`.
- VCLK table entries can be overwritten with BIOS or custom panel clock values at custom indexes.

Hardware state is modified directly through `SiS_SetReg*()` calls against VGA sequencer/CRTC ports and bridge Part1-Part4 ports, plus Chrontel-specific setters. The code also reads PCI config through `sisfb_read_lpc_pci_dword()` and `sisfb_read_nbridge_pci_dword()` for GPIO and FIFO calculations.

## Dependencies

This chunk depends on declarations/macros/tables from:

- `init301.h` for `struct SiS_Private`, register helpers, chip and flag constants, table struct definitions, and function declarations.
- `oem300.h` under `CONFIG_FB_SIS_300`.
- `oem310.h` under `CONFIG_FB_SIS_315`.
- Other source files or later chunks for helpers such as `SiS_GetModeFlag()`, `SiS_GetRefCRTVCLK()`, `SiS_SearchModeID()`, `SiS_GetOffset()`, `SiS_GetColorDepth()`, `SiS_GetFIFOThresholdIndex300()`, `SiS_GetFIFOThresholdB300()`, `SiS_GetLatencyFactor630()`, `SiS_CalcCRRegisters()`, `SiS_CalcLCDACRT1Timing()`, `SiS_DisplayOn/Off()`, `SiS_LoadDAC()`, Chrontel register accessors, and DDC/OEM routines.

Important runtime dependencies include a valid `VirtualRomBase` when `SiS_UseROM`/`SiS_ROMNew` paths are taken, initialized `SiS_Pr` table pointers, valid I/O port base fields, and accurate bridge type flags. Many computations assume table indexes from mode/ref tables are valid.

## Risks And Edge Cases

- The code is highly hardware-state-dependent. Calling order matters because many later helpers assume `SiS_VBInfo`, `SiS_TVMode`, `SiS_LCDInfo`, panel geometry, and timing fields were already populated.
- Several ROM reads use fixed offsets and computed table pointers. Incorrect `SiS_ROMNew`, bad BIOS contents, or invalid offset fields could select bad timing/clock/PWD/EMI values.
- Register writes are conditional on many overlapping chip/bridge flags. Misdetected bridge type can power down panels incorrectly, choose the wrong scaling path, or program unsupported Part2/Part4 registers.
- Busy-wait delay and retrace loops are timing-sensitive. Some waits have watchdogs, but panel power sequencing relies on magic constants and repeated delay loops.
- Arithmetic uses 16-bit and 32-bit intermediates in scaler/FIFO/clock calculations. Very large custom-mode values or inconsistent panel totals could overflow or divide by zero; most values appear expected to come from constrained mode tables.
- Several comments document known BIOS bugs, uncertain bridge behavior, and laptop-specific hacks. The EMI/PWD and TV color paths are especially risky because behavior varies by board, bridge revision, and BIOS.
- Custom mode handling bypasses or substitutes some table lookups, but later paths still depend on mode flags, CRTC scratch fields, and clock fields being initialized consistently.
- Preprocessor coverage matters. `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `SET_EMI`, `SET_PWD`, `SIS_CP`, and laptop hack macros produce materially different behavior and may hide uncompiled code paths.

## Unresolved Cross-Chunk References

- `SiS_SetCHTVReg()` starts at line 8146 and is incomplete at line 8163. The visible part computes `resindex` and begins deriving `TVType`; the actual Chrontel table selection and register writes continue in the next chunk.
- DDC prototypes at lines 376-394 are not defined in this range; DDC probing/read/write behavior must be researched in later lines.
- OEM and LCD finalization prototypes at lines 396-408 are not defined here; their integration with the register groups is unresolved in this chunk.
- Chrontel 701x helper prototypes at lines 366-369 are referenced by bridge enable/disable logic, but their definitions are outside this range.
- The higher-level mode-setting orchestrator that calls these group functions is not visible before line 8163, so the exact public mode-init entry path must be resolved in a later chunk.


### chunk_b86792e98664_0002 lines 8164-11379

# Chunk Research: chunk_b86792e98664_0002

Source path: `sources/linux/drivers/video/fbdev/sis/init301.c`
Line range: 8164-11379

## Scope

This chunk begins inside `SiS_SetCHTVReg()` and ends at the close of the SiS 300-series OEM helper block. It covers Chrontel TV encoder programming, 315-series Chrontel 7019 LCD/TV power sequencing, the main exported CRT2 setup orchestrator `SiS_SetCRT2Group()`, SiS30xLV backlight control, software I2C/DDC and Chrontel register access, 315/330/661 OEM timing/filter helpers, old-ROM LVDS finalization, and 300-series OEM LCD/TV adjustment helpers.

Most code in this range directly mutates VGA sequencer/CRTC registers, SiS bridge Part1/Part2/Part4 registers, Chrontel 700x/701x I2C registers, and cached fields in `struct SiS_Private`. Behavior is heavily gated by compile-time `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `SIS_CP`, and `SET_EMI`.

## APIs And Entry Points

- `SiS_SetCRT2Group(struct SiS_Private *SiS_Pr, unsigned short ModeNo)` is the main visible entry point. It locates mode data, computes refresh/data pointers, programs CRT2 register groups, applies LVDS/Chrontel/OEM special cases, enables the bridge/display, and returns `true`.
- `SiS_SiS30xBLOn()` and `SiS_SiS30xBLOff()` are exported SiS30xLV backlight controls declared in `init301.h`.
- Under `CONFIG_FB_SIS_315`, `SiS_Chrontel701xBLOn()` and `SiS_Chrontel701xBLOff()` are exported Chrontel 7019 panel backlight controls. Static companions in this chunk handle CH7019 LVDS setup, datapath resets, TV enable/disable, VSYNC toggling, PLL retry, and panel power sequencing.
- Chrontel register APIs include exported `SiS_SetCH700x()`, `SiS_SetCH701x()`, `SiS_GetCH700x()`, `SiS_GetCH701x()`, and `SiS_SetCH70xxANDOR()`, plus static dispatchers and low-level transfer helpers.
- DDC APIs include exported `SiS_HandleDDC()` and `SiS_ReadDDC1Bit()`. Static helpers initialize DDC routing, probe DDC device types, read EDID/VDIF blocks, send ACK/NACK, and bit-bang I2C start/stop/read/write operations.
- OEM helper entry points are static: `SiS_OEM310Setting()` and `SiS_OEM661Setting()` are called by `SiS_SetCRT2Group()` for 315+ chips; `SiS_OEM300Setting()` is called for pre-315 chips when enabled by ROM/OEM flags.

## Control Flow

The visible tail of `SiS_SetCHTVReg()` maps TV mode state to a Chrontel register table: NTSC/PAL underscan/overscan, PAL-M, PAL-N, and SOPAL. For CH700x (`SiS_IF_DEF_CH70xx == 1`, 300-series build), it refuses `resindex > 5`, writes mode/position/filter registers, sets PAL/NTSC current and black level, and applies NTSC/PAL FSCI, loop-filter, and ACIV rules. For CH701x (315-series build), it refuses `resindex > 6`, writes the larger CH7019 register set, adjusts NTSC-J fields, and toggles register `0x21` bit 1 for PAL-N/NTSC-J.

The CH7019 LCD path uses several small staged routines. `SiS_SetCH701xForLCD()` selects a hard-coded register table by chip (`SIS_740` vs others) and panel resolution, skips programming if registers already match, writes CH7019 LVDS timing/power registers, runs `SiS_ChrontelPowerSequencing()`, and applies extra SIS_740 Part1/CH7019 adjustments. `SiS_ChrontelDoSomething1()` selects TV/LVDS datapaths, resets the datapath, retries PLL setup through `SiS_ChrontelDoSomething2()`, and powers the panel through `SiS_ChrontelDoSomething3()`. `SiS_Chrontel701xOn()` enables TV output mode, with special handling for YPbPr/SCART and SIS_740 VSYNC reset.

`SiS_SetCRT2Group()` is the central mode-set sequence. It sets `ProgrammingCRT2`, resolves `ModeIdIndex`, sets `SiS_SelectCRT2Rate`, unlocks CRT2, obtains `RefreshRateTableIndex`, saves CRT2 info, optionally disables the bridge and writes CRT2 mode registers for `LowModeTests`, and exits early if `DisableCRT2Display` is set. Otherwise it computes CRT2 timing data, initializes LVDS descriptor data when needed, writes Group1 through Group5 registers for SiS video bridges, or for non-SiS bridges writes sync, modifies CRT1 CRTC, sets ECLK, and invokes Chrontel/LCD programming. It then applies 300-series or 315/661 OEM adjustments, enables the bridge, turns the display on, performs CH700x LCD-vs-TV disabling, and relocks CRT2 when appropriate.

DDC and Chrontel I2C control share the same bit-banged primitives. Public Chrontel accessors set `SiS_DDC_Index`, `SiS_DDC_Data`, `SiS_DDC_Clk`, negative masks, and device address, then call retry loops that issue I2C start, write device/register/data bytes, or restart for reads. CH700x access can fall back from SR index `0x11` data/clock bits to index `0x0a` if initial access fails before `SiS_ChrontelInit` is set.

`SiS_HandleDDC()` validates adapter and DDC type, routes the DDC pins with `SiS_InitDDCRegs()`, temporarily enables VGA access/display timing where needed, waits retraces, then either probes supported DDC device addresses or reads a DDC block. EDID reads validate checksum and, for DDC type 1, optionally reject CRT/LCD port mixups based on EDID input type and `DDCPortMixup`.

The 315/330 OEM path computes delay compensation from ROM, chipset defaults, bridge type, panel type, custom PCI/OEM identifiers, user/detected PDC values, and TV mode. It then programs Part1 registers `0x2d`, `0x35`, or `0x20`. TV-specific helpers set anti-flicker, edge enhancement, Y filters, and phase increments from ROM tables or internal tables. Newer 661/XGI paths use `SetDelayComp661()`, `SetCRT2SyncDither661()`, and `SetPanelParms661()` to handle new ROM LCD structures, RGB18 dithering/sync bits, and LVDS high/low panel parameters.

`SiS_FinalizeLCD()` is an old-ROM LVDS cleanup path. It bails for non-LVDS, new ROMs, custom panels, custom modes, and selected OEM machines; otherwise it applies panel-specific Part4/Part1/Part2 adjustments, restores backup Part1 registers for matching modes, or writes hard-coded expansion/centering defaults for 1024x768/1400x1050 cases.

The 300-series OEM path resolves an OEM mode table index with `SiS_SearchVBModeID()`, optionally computes LCD delay through `GetOEMLCDPtr()` and ROM/internal tables, and applies TV delay, flicker, phase, and Y-filter settings for TV output. `SetOEMLCDData()` is intentionally empty because its body is inside `#if 0`.

## State And Data Effects

- `SiS_Pr->SiS_SetFlag` is modified by `SiS_SetCRT2Group()` and temporarily by `SiS_SetCRT2ECLK()` outside the start of this chunk. `ProgrammingCRT2`, `LowModeTests`, `SetDOSMode`, and `LCDVESATiming` drive major branches.
- Mode, panel, bridge, and TV state come from `SiS_VBInfo`, `SiS_VBType`, `SiS_TVMode`, `SiS_LCDInfo`, `SiS_LCDResInfo`, `SiS_CustomT`, `UseCustomMode`, `SiS_ROMNew`, `SiS_UseROM`, `SiS_UseOEM`, `PDC`, `PDCA`, `LVDSHL`, `PanelXRes`, `PanelYRes`, `SiS_ModeType`, `SiS_VGAVDE`, and ROM bytes under `VirtualRomBase`.
- Register side effects are extensive: VGA SR/CR registers through `SiS_P3c4`/`SiS_P3d4`, bridge Part1/Part2/Part4 registers, CH700x/CH701x I2C registers, and DDC GPIO-like register bits.
- DDC/Chrontel helpers mutate shared I2C routing fields in `SiS_Private`: `SiS_DDC_DeviceAddr`, `SiS_DDC_ReadAddr`, `SiS_DDC_SecAddr`, `SiS_DDC_Port`, `SiS_DDC_Index`, `SiS_DDC_Data`, `SiS_DDC_Clk`, `SiS_DDC_NData`, `SiS_DDC_NClk`, and `SiS_ChrontelInit`.
- Backlight and power routines alter CH7019 registers `0x66`, `0x76`, `0x49`, `0x47`, `0x48`, `0x61`, `0x63`, `0x64`, `0x73`, `0x78`, and related panel/PLL registers.
- DDC reads fill the caller-provided `buffer` with up to 256 bytes and return either a checksum-like status, supported DDC flags, `0xFFFF` for failure, or `0xFFFE` for detected port mixup.

## Dependencies

- Earlier chunks define the beginning of `SiS_SetCHTVReg()`, `SiS_SetCRT2ECLK()`, CRT2 data computation, Group1-Group5 programming, CRT1 modification, bridge enable/disable, mode searching, mode tables, and many helper predicates.
- Later/other-file declarations in `init301.h`, `sis.h`, and surrounding code expose `SiS_SetCRT2Group()`, backlight APIs, and `SiS_HandleDDC()` to `init.c` and `sis_main.c`.
- The chunk depends on large static data tables not defined here or not fully visible here: Chrontel TV register tables, LCD/TV delay compensation tables, TV anti-flicker/edge/filter/phase tables, Barco panel tables, and SiS mode/ref/VCLK tables.
- Hardware access helpers are external to this slice: `SiS_SetReg*()`, `SiS_GetReg*()`, `SiS_WaitRetrace1()`, `SiS_WaitVBRetrace()`, `SiS_DDC2Delay()`, `SiS_LongDelay()`, `SiS_GenericDelay()`, and ROM macros such as `SISGETROMW`.
- Chip/bridge/panel macros and flags are required for correctness: `SIS_300`, `SIS_315H`, `SIS_330`, `SIS_340`, `SIS_661`, `SIS_740`, `XGI_20`, `VB_SISVB`, `VB_SISLVDS`, `VB_SIS30xBLV`, `VB_SIS301C`, `VB_NoLCD`, `SetCRT2To*`, `TVSet*`, `Panel_*`, `CUT_*`, and mode flag constants.

## Risks And Invariants

- Many ROM accesses trust pointer offsets after `SISGETROMW()` and then index by panel/mode-derived values. Bounds are not checked in this chunk; validity depends on BIOS layout flags and prior ROM validation.
- `SiS_SetCRT2Group()` appears to always return `true`, even after internal helper failures or early disabled-output paths. Callers cannot infer whether I2C/ROM/register programming fully succeeded.
- Chrontel and DDC share mutable I2C state in `SiS_Private`. A caller must not assume DDC pin routing survives a Chrontel register call or vice versa.
- I2C retry loops have bounded retries and can return failure sentinel values, but several callers ignore those failures or fold `0xFFFF` through bitwise operations, especially `SiS_SetCH70xxANDOR()`.
- `SiS_SearchVBModeID()` returns `0` both for not found and for a legitimate table index zero. `SiS_OEM300Setting()` treats zero as failure, so any mode mapped to index zero will skip OEM settings.
- Some functions contain hard-coded comments indicating uncertain hardware behavior, BIOS bugs, or incomplete knowledge. Examples include CH700x macrovision/FSCI handling, CH7019 register meanings, LVDSHL panel assumptions, and empty `SetOEMLCDData()`.
- Delay compensation logic has many overlapping fallbacks. User/detected `PDC` and `PDCA` intentionally override only selected branches; changing branch order can alter panel timing on specific OEM laptops.
- `SetDelayComp661()` uses pixel clock derived from `SiS_GetVCLK2Ptr()` and ROM byte `0x5b` for new ROM paths. Invalid `RTI`, custom clock state, or missing ROM pointer can produce wrong PDC writes.
- `SiS_FinalizeLCD()` restores cached backup Part1 registers only if `Backup_Mode == ModeNo`; otherwise it writes hard-coded centering/expansion defaults that are explicitly described as BIOS-dependent.
- Compile-time conditionals can remove entire support paths. A binary built only for 300 or only for 315 chips will compile different subsets of Chrontel, OEM, and panel logic.

## Unresolved Cross-Chunk References

- The chunk starts mid-function at line 8164. The function signature, `resindex` derivation, initial TV type selection, and local declarations for `SiS_SetCHTVReg()` are immediately before this range.
- Core CRT2 setup helpers called by `SiS_SetCRT2Group()` are defined earlier: `SiS_SearchModeID()`, `SiS_GetRatePtr()`, `SiS_SaveCRT2Info()`, `SiS_GetCRT2Data()`, `SiS_GetLVDSDesData()`, `SiS_SetGroup1()`, `SiS_SetGroup2()`, `SiS_SetGroup2_C_ELV()`, `SiS_SetGroup3()`, `SiS_SetGroup4()`, `SiS_SetGroup4_C_ELV()`, `SiS_SetGroup5()`, `SiS_SetCRT2Sync()`, `SiS_ModCRT1CRTC()`, and `SiS_SetCRT2ECLK()`.
- Static prototypes for CH7019 power helpers and OEM helpers appear earlier in the file; their call sites in bridge enable/disable logic are also before this chunk.
- New-ROM LCD structure helpers such as `GetLCDStructPtr661_2()` are referenced but not defined in this line range.
- Table definitions and struct field semantics for the SiS mode, ref, VCLK, Chrontel, LCD delay, TV filter, and Barco data require earlier file sections and headers.
- The final per-file report must merge this with earlier chunks to capture the complete CRT2 data pipeline and with later chunks if any code follows this 300-series OEM block.

