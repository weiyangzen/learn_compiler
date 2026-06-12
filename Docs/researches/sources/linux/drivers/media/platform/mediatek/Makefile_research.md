# Research: sources/linux/drivers/media/platform/mediatek/Makefile

## Purpose
This Makefile descends into all MediaTek media platform subdirectories so their local Kconfig-selected objects can be built.

## Important APIs/Data Structures
- Always adds `jpeg/`, `mdp/`, `vcodec/`, `vpu/`, and `mdp3/` through `obj-y`.

## Control Flow
There is no runtime control flow. Build control is delegated to each subdirectory Makefile.

## Dependencies
- Depends on each subdirectory having its own valid Makefile.
- Driver selection is handled inside those subdirectories through their Kconfig symbols.

## Integration Points
- Ensures the MediaTek JPEG codec Makefile participates in the kernel build.
- Keeps MediaTek platform families under one build entry point.

## Risks
- Because all subdirectories are traversed unconditionally, stale Makefiles or syntax issues in any child directory can affect unrelated MediaTek builds.
- Object selection must be correct in each child Makefile to avoid building disabled drivers.

## Test/Build Signals
- A MediaTek media build should enter all five listed subdirectories.
- Enabling `CONFIG_VIDEO_MEDIATEK_JPEG` should result in the JPEG subdirectory contributing its selected objects.
