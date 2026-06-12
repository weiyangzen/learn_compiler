# Research: sources/linux/drivers/video/fbdev/sis/init.c

## Purpose

`init.c` is the CRT1 mode-initialization engine for the SiS framebuffer driver. It supports the SiS 300-family, SiS 315-family, and XGI-compatible chips by selecting chip-specific timing tables, initializing VGA I/O port addresses, probing video bridge and ROM layout state, and programming VGA sequencer, CRTC, attribute, graphics, DAC, FIFO, and bridge-facing registers for a requested mode.

The file is intentionally low level: most behavior is register programming around `struct SiS_Private`, with build-time branches for `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`. Its top-level entry point is `SiSSetMode()`, while the remaining exported helpers support mode lookup, register access, DAC loading, CRT timing conversion, and caller-controlled panel flags.

## Important APIs/Data Structures

- `SiSInitPtr(struct SiS_Private *SiS_Pr)` selects either `InitTo300Pointer()` or `InitTo310Pointer()` based on `ChipType`, filling the `SiS_Private` table-pointer fields from static tables in `init.h`, `300vtbl.h`, and `310vtbl.h`.
- `SiS_GetModeID_LCD()`, `SiS_GetModeID_TV()`, and `SiS_GetModeID_VGA2()` map a requested resolution, depth index, bridge flags, panel traits, and TV format flags to the driver's internal mode number.
- `SiS_SetReg*()` and `SiS_GetReg*()` are thin I/O wrappers around `outb/outw/outl` and `inb/inw/inl`; `SiS_SetRegANDOR()`, `SiS_SetRegAND()`, and `SiS_SetRegOR()` implement read/modify/write helpers for indexed registers.
- `SiSRegInit()` derives all VGA, CRT2 part, DDC, video capture, and video playback I/O ports from `SiS_Pr->IOAddress`.
- `SiS_SearchModeID()`, `SiS_GetModeFlag()`, `SiS_GetModePtr()`, `SiS_GetRefCRTVCLK()`, `SiS_GetRefCRT1CRTC()`, `SiS_GetColorDepth()`, and `SiS_GetOffset()` interpret the mode, refresh, and timing tables reached through `SiS_Private`.
- `SiS_LoadDAC()` loads MDA/CGA/EGA/VGA palette data, choosing CRT1 DAC ports or CRT2 Part5 ports depending on `SiS_SetFlag`, `SiS_VBInfo`, and bridge type.
- `SiS_CalcCRRegisters()`, `SiS_CalcLCDACRT1Timing()`, and `SiS_Generic_ConvertCRData()` translate custom or LCD-adapted timing fields into SiS CRTC register bytes or Linux `fb_var_screeninfo` margins.
- The central mutable data structure is `struct SiS_Private`; this file expects it to carry chip identity, video memory pointers, ROM base, mode tables, panel geometry, custom mode timing, bridge flags, register base ports, and many derived state bits.

## Control Flow

`SiSSetMode()` is the main orchestration path. It normalizes the incoming mode number, initializes table pointers and I/O ports, detects system flags, unlocks sequencer register access, enables PCI/MMIO/engines, detects LVDS/Chrontel/Trumpion/Conexant-style outputs, determines whether the option ROM can be trusted, unlocks CRT2, resolves the mode ID, probes the bridge type, initializes video-bridge programming state, gathers output and panel information, validates required framebuffer memory, and then programs CRT1 and optionally CRT2.

CRT1 programming is delegated to `SiS_SetCRT1Group()`. That routine selects the standard register table, optionally disables the bridge for low-mode tests, resets segment registers, writes sequencer/misc/CRTC/attribute/graphics registers, clears extended registers, resets VCLK, chooses the refresh table, writes sync/CRTC/offset/VCLK data, sets chip-family-specific FIFO thresholds, writes mode-control registers, optionally handles XGI dual-chip state, loads the DAC, clears the framebuffer, and enables display after retrace when CRT2 is not driving the active path.

Mode lookup is split by output class. LCD selection handles LVDS, SiS bridge LCD, custom panel cuts, FSTN, Trumpion restrictions, and over-1280 bridge capability flags. TV selection distinguishes Chrontel from SiS TV bridges and gates modes by PAL, PAL-M, YPbPr, HiVision, 750p, and 1080i flags. VGA2 selection is a thin bridge-capability filter around the generic internal `SiS_GetModeID()` mapper.

The timing path branches between table-driven and custom modes. Table-driven paths use `SiS_RefIndex`, `SiS_CRT1Table`, `SiS_VCLKData`, and `SiS_VBVCLKData`; custom paths consume `C*` fields in `SiS_Private`, populate `CCRT1CRTC`, and feed the same register writers.

## Dependencies

This file includes `init.h` for common static tables and structure definitions, plus `300vtbl.h` and/or `310vtbl.h` under `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`. It depends on `init.h` pulling in `initdef.h`, `vgatypes.h`, `vstruct.h`, Linux I/O and framebuffer headers, `sis.h`, and `video/sisfb.h`.

Several functions called here are not defined in this file: bridge and output helpers such as `SiS_GetVBInfo()`, `SiS_SetYPbPr()`, `SiS_SetTVMode()`, `SiS_GetLCDResInfo()`, `SiS_SetCRT2Group()`, `SiS_DisableBridge()`, `SiS_UnLockCRT2()`, `SiS_WaitRetrace1()`, `SiS_IsDualEdge()`, `SiS_IsVAMode()`, `SiS_GetVCLK2Ptr()`, and `SiS_GetRatePtr()` must be provided by the surrounding SiS driver sources. The FIFO paths also rely on PCI access helpers such as `sisfb_read_nbridge_pci_dword()`, `sisfb_write_nbridge_pci_dword()`, `sisfb_read_mio_pci_word()`, and `sisfb_write_nbridge_pci_byte()`.

Hardware access depends on x86-style VGA I/O port semantics, indexed register pairs, MMIO framebuffer clearing via `memset_io()`, and the exact bit definitions/macros supplied by the included SiS headers.

## Integration Points

The framebuffer driver should call `SiSInitPtr()`/`SiSRegInit()` before using table pointers or register ports, though `SiSSetMode()` performs both internally for the full mode-set path. Public mode-ID helpers let higher-level code convert Linux framebuffer requested geometry into a SiS BIOS-like mode number for LCD, TV, or VGA2 outputs.

`SiSSetMode()` integrates CRT1 and CRT2 programming: CRT1 is programmed when simultaneous scan, LCDA, or direct CRT1 operation is active; CRT2 is programmed through `SiS_SetCRT2Group()` when bridge flags request simultaneous scan, switched CRT2, or LCDA. The file also feeds Linux mode reporting through `SiS_Generic_ConvertCRData()`, which decodes SiS CR data into `fb_var_screeninfo` margins and sync lengths.

Panel-specific integration is through `SiS_SetEnableDstn()` and `SiS_SetEnableFstn()`, panel dimensions and flags in `SiS_Private`, and the LVDS/bridge timing tables selected during pointer initialization.

## Risks

- Most routines directly mutate hardware registers and assume callers have correct `SiS_Private` chip identity, ports, bridge flags, and table pointers. Bad state can program the wrong register bank or timing values.
- The mode-ID helpers index four-element `ModeIndex_*` arrays using `Depth`; callers must pass the expected depth index rather than an arbitrary bits-per-pixel value.
- `SiSDetermineROMLayout661()` and ROM-dependent setup read fixed offsets from `VirtualRomBase`; an invalid or undersized ROM mapping would make the heuristics unsafe.
- Build-time configuration changes can remove whole chip-family implementations. `SiSInitPtr()` returns `false` if the requested chip family was not compiled in, but `SiSSetMode()` does not check that return value before continuing.
- Several comments mark uncertainty or disabled code paths, especially XGI/SiS340 handling, dual-chip setup, register locking, and undocumented FIFO/video registers.
- Early returns after unlocking registers or changing bridge state can leave partial state changes if mode search or memory-size validation fails.

## Test/Build Signals

Compile coverage should include both `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315` because large blocks are conditionally built and pointer initialization differs by family. Useful build signals are warnings around pointer casts between `SiS_VCLKData` and `SiS_VBVCLKData`, unused static functions under one-family builds, and missing external bridge helpers.

Runtime validation needs real or emulated SiS hardware because behavior is mostly port I/O. High-signal checks include successful `SiSSetMode()` for standard VGA modes and extended modes, LCD/TV/VGA2 mode-ID lookup for representative bridge flags, framebuffer clear behavior for text/CGA/EGA/graphics modes, and register trace comparison around sequencer, CRTC, DAC, FIFO, and Part1-Part5 bridge programming. For non-hardware tests, `SiS_Generic_ConvertCRData()` and `SiS_CalcCRRegisters()` are the most isolated functions and can be exercised with synthetic timing data.
