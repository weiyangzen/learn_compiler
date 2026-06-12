# Research: sources/linux/drivers/media/platform/qcom/Kconfig

## Purpose

This Kconfig fragment groups Qualcomm media platform drivers and includes the CAMSS, Iris, and Venus driver configuration fragments.

## Important APIs/Data Structures

- The file declares a menu comment, `Qualcomm media platform drivers`.
- It uses three `source` directives for `drivers/media/platform/qcom/camss/Kconfig`, `iris/Kconfig`, and `venus/Kconfig`.

## Control Flow

- Kconfig parsing enters this file from the media platform tree, displays the Qualcomm section comment, and then parses each sourced child Kconfig file in order.
- It declares no symbols itself; all selectable options come from the included child fragments.

## Dependencies

- Depends on the referenced child Kconfig files being present and syntactically valid.
- The paths are kernel-tree relative, not relative to this file's directory.

## Integration Points

- This is the entry point that makes `VIDEO_QCOM_CAMSS` and sibling Qualcomm media symbols visible to menuconfig and build configuration.
- The matching `sources/linux/drivers/media/platform/qcom/Makefile` unconditionally descends into the same subdirectories.

## Risks

- Removing or renaming a child Kconfig without updating this file would break Kconfig parsing.
- Because this file has no guards of its own, child fragments must carry all real dependency constraints.

## Test/Build Signals

- `make menuconfig` or `make olddefconfig` should parse the Qualcomm media section without missing-source errors.
- Enabling child symbols should lead to corresponding object selection in the Qualcomm media Makefiles.
