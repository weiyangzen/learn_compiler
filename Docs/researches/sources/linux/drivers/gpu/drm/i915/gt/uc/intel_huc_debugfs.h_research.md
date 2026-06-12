# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc_debugfs.h

## Purpose

This header declares the HuC debugfs registration entry point. It keeps HuC debugfs integration available to the uC debugfs aggregator without exposing debugfs implementation details.

## Important APIs/Data Structures

The only API is `intel_huc_debugfs_register(struct intel_huc *huc, struct dentry *root)`. The header forward-declares `struct intel_huc` and `struct dentry` and uses a simple include guard.

## Control Flow

`intel_uc_debugfs_register` calls this function after creating the shared `uc` debugfs directory. The implementation decides whether the HuC is supported and then registers the `huc_info` file.

## Dependencies

The header has no heavy includes. It relies on callers and the implementation file to include the concrete HuC and debugfs definitions.

## Integration Points

This is the compile-time link between the shared uC debugfs code and the HuC-specific debugfs implementation. It also stabilizes the registration prototype for any future HuC debugfs callers.

## Risks

The API assumes the `root` dentry and `huc` pointer lifetimes are managed by the parent GT/uC debugfs lifecycle. Since it provides no inline behavior, functional risks are in the implementation rather than this declaration.

## Test/Build Signals

Build signals are limited to prototype consistency with `intel_huc_debugfs.c`. Runtime signals are indirect through the presence and behavior of the `huc_info` debugfs node.
