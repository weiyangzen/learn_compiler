# Research: sources/linux/arch/powerpc/kernel/kdebugfs.c

## Purpose
This file creates the top-level PowerPC debugfs directory and exports its dentry so other architecture code can place debugfs files beneath it.

## Important APIs/data structures
- Exported global: `arch_debugfs_dir`.
- Init hook: `arch_kdebugfs_init`.

## Control flow
- During `arch_initcall`, `arch_kdebugfs_init` creates a `powerpc` directory at the debugfs root and stores the resulting dentry in `arch_debugfs_dir`.

## Dependencies
- Debugfs and initcall infrastructure from the generic kernel.

## Integration points
- Other PowerPC files, such as IOMMU debugfs support, can attach children under the exported `arch_debugfs_dir`.

## Risks
- The file is minimal; failure modes are mostly delegated to debugfs internals.
- Consumers need to tolerate the directory being absent if debugfs is disabled.

## Test/build signals
- Runtime signal is the presence of `/sys/kernel/debug/powerpc` when debugfs is available.
- No direct tests exist.
