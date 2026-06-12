# Research: sources/linux/drivers/media/platform/qcom/Makefile

## Purpose

This Makefile makes the Qualcomm media platform subdirectories part of the kernel build traversal.

## Important APIs/Data Structures

- `obj-y += camss/`
- `obj-y += iris/`
- `obj-y += venus/`

## Control Flow

- Kbuild always descends into the CAMSS, Iris, and Venus subdirectories when the parent Qualcomm media directory is visited.
- Actual object inclusion is controlled inside each child Makefile by their own `obj-$(CONFIG_...)` rules.

## Dependencies

- Depends on the listed subdirectories and their Makefiles existing.
- Pairs with `sources/linux/drivers/media/platform/qcom/Kconfig`, which sources the child configuration fragments.

## Integration Points

- Enables `camss/Makefile` to build `qcom-camss.o` when `CONFIG_VIDEO_QCOM_CAMSS` is selected.
- Provides the parent-level Kbuild hook for all Qualcomm media platform drivers.

## Risks

- Unconditional subdirectory traversal is normal for Kbuild, but stale directory names would fail the build traversal.
- Any new Qualcomm media subdriver needs both Kconfig sourcing and Makefile descent to be discoverable and buildable.

## Test/Build Signals

- A configured kernel build should enter `drivers/media/platform/qcom/camss`, `iris`, and `venus`.
- With `CONFIG_VIDEO_QCOM_CAMSS=m` or `y`, the CAMSS child Makefile should contribute `qcom-camss.o`.
