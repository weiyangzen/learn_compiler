# Research: sources/linux/drivers/video/fbdev/sis/sis.h

## Purpose
This is the central private header for the SiS Linux framebuffer driver. It defines driver versioning, PCI IDs, fbdev acceleration IDs, capability flags, register offsets, bridge/output bitfields, MMIO helpers, LCD and command-queue enums, VRAM heap structures, the main `struct sis_video_info`, and cross-file function prototypes.

## Important APIs and Data Structures
Important macros include version values `VER_MAJOR`, `VER_MINOR`, `VER_LEVEL`, debug helpers `DPRINTK()` and `TWDEBUG()`, fallback PCI and fb acceleration IDs, capability bits such as `HW_CURSOR_CAP` and `MMIO_CMD_QUEUE_CAP`, command queue and hardware cursor sizes, sequencer/CRTC/DAC/bridge register offsets, register aliases such as `SISSR` and `SISPART1`, and bridge masks such as `VB_SISBRIDGE`, `VB_VIDEOBRIDGE`, `VB2_SISBRIDGE`, and `VB2_SISTVBRIDGE`.

The file declares low-level register access functions `SiS_SetReg*()` and `SiS_GetReg*()`, initialization APIs such as `SiSInitPtr()`, `SiSSetMode()`, and `SiSRegInit()`, CRT2 APIs imported from the bridge code, fbcon acceleration entry points, and exported memory helpers `sis_malloc()`/`sis_free()`.

Core data structures include `enum _SIS_LCD_TYPE`, `enum _SIS_CMDTYPE`, the VRAM heap nodes `struct SIS_OH`, `struct SIS_OHALLOC`, `struct SIS_HEAP`, and the large per-device state object `struct sis_video_info`.

## Control Flow
The header itself has no executable flow, but it defines the state and branch vocabulary for the driver. Probe and mode-setting code fill `struct sis_video_info`, initialize `SiS_Pr`, map video/MMIO memory, detect bridge and panel state, and then call the declared initialization and acceleration routines. Acceleration code uses the MMIO helper macros and fields such as `video_linelength`, `DstColor`, `CommandReg`, and `cmdqueuelength`.

## Dependencies
The header depends on `<video/sisfb.h>`, `vgatypes.h`, `vstruct.h`, Linux spinlocks, framebuffer types, PCI device naming, and MMIO accessors such as `readb()`/`writel()` from the includer environment. Many declarations are conditionally available under `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, or `CONFIG_COMPAT`.

## Integration Points
Every major SiS fbdev component integrates through this header: PCI probe, BIOS parsing, CRT1/CRT2 mode initialization, DDC, Chrontel/SiS bridge handling, fbcon acceleration, hardware cursor reservation, video memory heap allocation, ioctl info reporting, and exported SiS memory allocation helpers. `struct sis_video_info` is the shared private `fb_info->par` payload used by the driver and acceleration routines.

## Risks
This file is a broad coupling point. Changes to bit masks, register offsets, or `struct sis_video_info` fields can affect unrelated paths such as mode setting, acceleration, heap allocation, or ioctl reporting. Some fallback constants duplicate kernel-wide PCI/fb IDs and must remain compatible with the rest of the kernel. MMIO macros perform raw device access and rely on valid mappings. Conditional declarations can leave family-specific paths unbuilt unless both 300 and 315 configurations are tested.

## Test and Build Signals
Build signals include clean compilation of the full SiS fbdev module with 300-family support, 315-family support, and compatibility options. Runtime signals include successful PCI identification, MMIO and video memory mapping, correct bridge detection, stable mode switching, working fbcon operations, sane ioctl info, and absence of unresolved symbol or structure-layout mismatches across the driver.
