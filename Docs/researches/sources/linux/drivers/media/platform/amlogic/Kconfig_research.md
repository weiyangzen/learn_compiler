# Research: sources/linux/drivers/media/platform/amlogic/Kconfig

## Purpose
This Kconfig fragment groups Amlogic media platform drivers. It provides a comment heading and sources child Kconfig files for the C3 media pipeline and Meson GE2D.

## Important APIs/Data Structures
The file itself declares no selectable symbols. Its important entries are `source "drivers/media/platform/amlogic/c3/Kconfig"` and `source "drivers/media/platform/amlogic/meson-ge2d/Kconfig"`.

## Control Flow
When the top-level media platform Kconfig includes this file, Kconfig immediately includes the C3 and Meson GE2D child fragments. Selectable options are defined in those descendants.

## Dependencies
Dependencies are inherited from the parent `MEDIA_PLATFORM_DRIVERS` block and from each sourced child. For this work item, the relevant child chain leads to `VIDEO_C3_ISP`.

## Integration Points
This file is sourced by `drivers/media/platform/Kconfig`. It is paired with `drivers/media/platform/amlogic/Makefile`, which descends into the corresponding source directories.

## Risks
Because this file is only an include hub, the main risk is omitting a child Kconfig or creating mismatch with the Amlogic Makefile. Ordering should stay coherent with local conventions.

## Test/Build Signals
Kconfig parsing should expose child Amlogic options when media platform drivers are enabled. `VIDEO_C3_ISP` visibility confirms the include path through `amlogic/c3/Kconfig` and `amlogic/c3/isp/Kconfig`.
