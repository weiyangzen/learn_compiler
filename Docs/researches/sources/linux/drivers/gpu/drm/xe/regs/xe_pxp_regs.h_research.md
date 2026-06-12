# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_pxp_regs.h

## Purpose
This header defines KCR/PXP registers for platforms with a media GT, covering display media writes, hardware DRM session status, and global termination.

## Important APIs/Data Structures
It exposes `KCR_INIT`, `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`, `KCR_SIP`, and `KCR_GLOBAL_TERMINATE`.

## Control Flow
There are no functions. PXP/KCR control code writes initialization bits, reads session-in-play status, and triggers session termination through these registers.

## Dependencies
It includes `regs/xe_regs.h`, which provides the typed register helpers.

## Integration Points
The definitions integrate with protected content and media GT setup/teardown flows.

## Risks
The file explicitly states the registers are valid only on platforms with a media GT; unguarded access on other platforms can fault or corrupt unrelated state. Global termination has security and user-visible playback implications.

## Test/Build Signals
Compile coverage comes from PXP users. Runtime signals include successful KCR initialization, accurate SIP status, and correct session termination behavior on media-GT platforms.
