# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe_debugfs.h

## Purpose
This header declares the PPE debugfs lifecycle functions used by the platform driver.

## Important APIs/Data Structures
- `void ppe_debugfs_setup(struct ppe_device *ppe_dev)` creates the debugfs tree and files.
- `void ppe_debugfs_teardown(struct ppe_device *ppe_dev)` removes the debugfs tree.
- It includes `ppe.h` for `struct ppe_device`.

## Control Flow
The header has no runtime flow. It defines the call boundary between `ppe.c` and `ppe_debugfs.c`.

## Dependencies
It depends on the PPE private device definition. The implementation behind the prototypes depends on debugfs, seq_file, and regmap.

## Integration Points
`ppe.c` invokes setup after `ppe_hw_config()` succeeds and teardown during remove. The declarations keep debugfs details out of the platform driver.

## Risks
The functions are unconditional prototypes; behavior when debugfs is unavailable is determined by the implementation and kernel configuration. Callers must pass a fully initialized `ppe_device` with a valid `regmap` and `dev`.

## Test/Build Signals
Compile-time signal is successful linkage of `ppe.c` with `ppe_debugfs.c`. Runtime signal is debugfs directory creation and clean removal on platform driver unbind.
