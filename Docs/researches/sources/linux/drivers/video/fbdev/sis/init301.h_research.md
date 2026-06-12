# Research: sources/linux/drivers/video/fbdev/sis/init301.h

## Purpose
This header is the bridge-initialization interface for the SiS fbdev driver. It collects prototypes used by the CRT2/video-bridge initialization code, including SiS 30x bridge setup, Chrontel encoder access, DDC handling, LCD/TV mode selection, and calls back into the generic CRT1 initialization helpers.

## Important APIs and Data Structures
The file exposes bridge control functions such as `SiS_UnLockCRT2()`, `SiS_EnableCRT2()`, `SiS_DisableBridge()`, `SiS_SetCRT2Group()`, `SiS_SiS30xBLOn()`, and `SiS_SiS30xBLOff()`. Mode-selection helpers include `SiS_GetVBInfo()`, `SiS_SetTVMode()`, `SiS_SetYPbPr()`, `SiS_GetLCDResInfo()`, `SiS_GetRatePtr()`, `SiS_GetVCLK2Ptr()`, and `SiS_GetResInfo()`. External encoder and monitor-detection APIs include `SiS_SetCH700x()`, `SiS_GetCH700x()`, `SiS_SetCH701x()`, `SiS_GetCH701x()`, `SiS_SetCH70xxANDOR()`, `SiS_ReadDDC1Bit()`, and `SiS_HandleDDC()`.

All functions operate primarily on `struct SiS_Private`, which is defined through `vstruct.h` and carries chip type, bridge flags, register ports, timing tables, and BIOS-derived state. The header also reuses mode and bridge bit definitions from `initdef.h`.

## Control Flow
This header does not implement control flow, but it defines the call graph boundary between generic mode initialization and CRT2 bridge programming. A typical bridge mode path searches the mode table, derives display flags, computes LCD/TV/YPbPr settings, selects a secondary pixel clock, enables or disables the bridge, then programs the bridge group and backlight. DDC helpers provide a side path for detecting attached devices before selecting the CRT2 target.

## Dependencies
The header includes `initdef.h`, `vgatypes.h`, `vstruct.h`, Linux type and fb headers, `sis.h`, and `<video/sisfb.h>`. It conditionally exposes additional prototypes under `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`, so consumers must be compiled with matching chip-family support.

## Integration Points
`init301.c` is the expected implementation owner, while generic initialization routines from `init.c` are declared here as extern dependencies. The main fbdev driver includes these prototypes through `sis.h`/initialization paths when setting CRT1 and CRT2 modes, handling hotplug/DDC, controlling backlight, and translating driver-visible `vbflags` into register programming.

## Risks
The API surface is tightly coupled to `struct SiS_Private` internals and to shared mode-table indices. Many functions accept raw `ModeNo`, `ModeIdIndex`, refresh-table indices, and bitfield flags; an incorrect index or stale bridge flag can select the wrong timing or program the wrong encoder. Conditional prototypes mean mismatched Kconfig coverage can hide build errors until a specific chip family is enabled.

## Test and Build Signals
Build coverage comes from compiling the SiS fbdev driver with `CONFIG_FB_SIS`, and separately with `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`. Runtime signals include successful CRT2 mode programming, backlight on/off transitions, Chrontel register access where present, DDC reads returning sane monitor data, and no unresolved symbols between `init301.c`, `init.c`, and the fbdev core.
