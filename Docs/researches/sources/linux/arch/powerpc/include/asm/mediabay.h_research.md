# Research: sources/linux/arch/powerpc/include/asm/mediabay.h

## Purpose
Declares the PMAC media-bay helper interface used by drivers that must cooperate with hot-swappable bay devices. It mainly provides content-type constants and optional lock/check helpers.

## Important APIs/Data Structures
Important definitions are the bay-content constants `MB_FD`, `MB_FD1`, `MB_SOUND`, `MB_CD`, `MB_PCI`, `MB_POWER`, and `MB_NO`, plus the APIs `check_media_bay()`, `lock_media_bay()`, and `unlock_media_bay()`.

## Control Flow
Compile-time control flow depends on `CONFIG_PMAC_MEDIABAY`: with it enabled, callers get real externs; otherwise they get stubs that report `MB_NO` and perform no locking. Runtime users typically query bay contents and then lock/unlock callbacks while initializing devices such as ATA hardware.

## Dependencies
Dependencies are minimal: the file forward-declares `struct macio_dev` and assumes the real implementation exists in PMAC mediabay support code when enabled.

## Integration Points
Its integration point is coordination between generic or MacIO-based device drivers and the platform mediabay manager so hot-swap transitions do not race with probe or I/O setup.

## Risks
Risk is feature-assumption drift. Drivers that fail to tolerate the stubbed `MB_NO` behavior on non-mediabay configs can mis-detect devices, and callers must respect the comment that transient states may also appear as `MB_NO` during transitions.

## Test/Build Signals
Build signals are driven by `CONFIG_PMAC_MEDIABAY`. Runtime validation should include hot-swap detection and driver coordination on actual mediabay hardware, plus no-op behavior on builds without the feature.
