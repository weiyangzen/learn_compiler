# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.c

## Purpose
`s5p_mfc_cmd.c` selects the firmware command backend for the detected MFC hardware generation. It is a small dispatch bridge between platform variant detection and the v5 or v6-plus command tables.

## Important APIs/Data Structures
The exported function is `s5p_mfc_init_hw_cmds(struct s5p_mfc_dev *dev)`. It writes `dev->mfc_cmds`, a `const struct s5p_mfc_hw_cmds *`, using `s5p_mfc_init_hw_cmds_v6()` when `IS_MFCV6_PLUS(dev)` is true and `s5p_mfc_init_hw_cmds_v5()` otherwise.

## Control Flow
Probe code initializes variant data first, then calls `s5p_mfc_init_hw_cmds(dev)`. Later firmware lifecycle, sleep/wakeup, and instance open/close paths call through `dev->mfc_cmds` via `s5p_mfc_hw_call`.

## Dependencies
The file depends on `s5p_mfc_common.h` for `struct s5p_mfc_dev` and version macros, `s5p_mfc_cmd.h` for the command table type, and the v5/v6 command backend headers for table factories.

## Integration Points
Its main integration point is `s5p_mfc_probe()` in `s5p_mfc.c`, which calls it after `s5p_mfc_init_hw_ops(dev)`. `s5p_mfc_ctrl.c` and operation code depend on `dev->mfc_cmds` being valid before hardware initialization.

## Risks
The selection is binary: all v6, v7, v8, v10, and v12 hardware share the v6 command backend. Any generation whose firmware command protocol diverges would require a new branch here. If `dev->variant` is unset before this call, `IS_MFCV6_PLUS(dev)` would dereference invalid data.

## Test/Build Signals
Build signals are link coverage for both backend factory functions. Runtime signals are successful sys-init, sleep/wakeup, open-instance, and close-instance commands on both v5 and v6-plus hardware.
