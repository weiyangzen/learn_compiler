# Research: sources/linux/drivers/iommu/iommu-debugfs.c

## Purpose
Creates the top-level IOMMU debugfs directory and emits a prominent security warning when IOMMU debugfs support is enabled.

## Important APIs/Data Structures
Exports global `struct dentry *iommu_debugfs_dir` and defines `iommu_debugfs_setup()`.

## Control Flow
`iommu_debugfs_setup()` checks whether the directory already exists; if not, it creates `/sys/kernel/debug/iommu` and prints a multi-line warning about exposing internal IOMMU data.

## Dependencies
Depends on debugfs, generic IOMMU headers, PCI headers, and kernel logging.

## Integration Points
Called from generic IOMMU initialization. Vendor IOMMU drivers use `iommu_debugfs_dir` as the parent for their own debugfs entries.

## Risks
Debugfs exposure can leak security-sensitive IOMMU internals, which is why this file prints a strong warning. Creation failure is not explicitly checked in this subset.

## Test/Build Signals
Build requires debugfs support. Runtime signal is the existence of `/sys/kernel/debug/iommu` and the boot warning when enabled.
