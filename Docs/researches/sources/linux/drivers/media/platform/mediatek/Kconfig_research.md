# Research: sources/linux/drivers/media/platform/mediatek/Kconfig

## Purpose
This Kconfig file is the top-level MediaTek media platform menu that includes JPEG, MDP, VCODEC, VPU, and MDP3 submenus.

## Important APIs/Data Structures
- Adds the comment `Mediatek media platform drivers`.
- Sources `drivers/media/platform/mediatek/jpeg/Kconfig`, `mdp/Kconfig`, `vcodec/Kconfig`, `vpu/Kconfig`, and `mdp3/Kconfig`.

## Control Flow
There is no runtime control flow. The file controls Kconfig menu inclusion for MediaTek media driver families.

## Dependencies
- Depends on the existence and validity of the sourced Kconfig files.
- Specific driver dependencies are delegated to each child Kconfig.

## Integration Points
- Integrates the MediaTek JPEG codec option into the broader media platform configuration tree.
- Aligns with the sibling Makefile that always descends into the listed subdirectories.

## Risks
- A missing or invalid child Kconfig breaks menu parsing for the whole MediaTek platform group.
- Top-level dependency constraints are intentionally absent, so each child must fully express its own requirements.

## Test/Build Signals
- Kconfig parsing should include all five child menus.
- Enabling a child driver such as `VIDEO_MEDIATEK_JPEG` validates this top-level source chain.
