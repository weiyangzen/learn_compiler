# Research: sources/linux/include/video/trident.h

## Purpose
This header supplies debug/output macros, supported Trident PCI IDs, LCD policy values, sequencer/CRTC/graphics register indexes, graphics-engine offsets, and ROP constants for the Trident framebuffer driver.

## Important APIs/Data Structures
There are no structs or functions. Important macro groups are PCI IDs such as `CYBER9320`, `TGUI9440`, `BLADE3D`, and `CYBERBLADEXPm16`; LCD mode selectors `LCD_STRETCH`, `LCD_CENTER`, and `LCD_BIOS`; register indexes for sequencer (`RevisionID`, `NewMode*`, `MCLK*`, `Clock*`), CRTC extensions (`LinearAddReg`, `HorizOverflow`, cursor registers), graphics extensions (`CyberControl`, `FPConfig`, `VertStretch`, `BiosMode`), and acceleration engine offsets (`STATUS`, `CMD`, `ROP`, `COLOR`, `SRC*`, `DST*`).

## Control Flow
The driver uses PCI IDs to select chip paths, unlocks extended registers through sequencer/protection values, configures clocks, memory, LCD stretch/center behavior, cursor registers, and acceleration engine commands. Debug macros expand to `printk` only when `TRIDENTFB_DEBUG` is set.

## Dependencies
The header assumes kernel logging helpers such as `printk` and `pr_info` are available in includers. It does not include PCI or fbdev headers itself.

## Integration Points
It integrates with PCI probe tables, Trident mode-setting code, LCD panel handling, hardware cursor support, and 2D acceleration paths.

## Risks
Register names such as `STATUS` are generic and can collide if included with other hardware headers. Some PCI ID comments indicate synthetic or aliased IDs, so detection logic must be careful. Unlock/protection register misuse can leave extended registers inaccessible or alter legacy VGA state unexpectedly.

## Test/Build Signals
Build signals include successful compilation of Trident framebuffer code using the macro names. Runtime signals include correct chip detection, stable LCD stretch/center behavior, functioning cursor registers, and successful accelerated copy/fill operations using the ROP constants.
