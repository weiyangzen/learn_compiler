# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.h

## Purpose

This header declares the shared uC debugfs registration function. It lets GT debugfs setup code attach the uC debugfs subtree without depending on the implementation details in `intel_uc_debugfs.c`.

## Important APIs/Data Structures

The sole public function is `intel_uc_debugfs_register(struct intel_uc *uc, struct dentry *gt_root)`. The header forward-declares `struct intel_uc` and `struct dentry`, and uses a small include guard.

## Control Flow

Callers pass the initialized `intel_uc` object and the GT debugfs root. The implementation creates a `uc` subdirectory, adds the usage file, and delegates component-specific registration.

## Dependencies

The header has no concrete includes, keeping compile dependencies small. Concrete uC and debugfs definitions are required only by callers or by the implementation file.

## Integration Points

This declaration connects GT-level debugfs setup with the uC debugfs aggregator. It indirectly enables GuC, GSC, and HuC debugfs registration because the implementation fans out to those components.

## Risks

The function relies on the caller to pass a valid `intel_uc` object and a live GT debugfs root. Since debugfs is optional diagnostics, failure modes are intentionally non-fatal and handled in the implementation.

## Test/Build Signals

Build validation is prototype consistency with `intel_uc_debugfs.c`. Runtime validation is indirect through creation of the `uc` debugfs directory and its child files on supported platforms.
