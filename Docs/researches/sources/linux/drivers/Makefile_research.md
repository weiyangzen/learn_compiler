# Research: sources/linux/drivers/Makefile

## Purpose
This is the top-level kbuild Makefile for the Linux `drivers/` subtree. It determines which driver subdirectories are compiled and the relative order in which they are visited.

## Important APIs/data structures
- `obj-y += ...` and `obj-$(CONFIG_...) += ...` assignments: kbuild’s core inclusion mechanism.
- Comments documenting required ordering constraints, e.g. GPIO after pinctrl, GPU after IOMMU, and `char/ipmi/` before ACPI.

## Control flow
During kbuild evaluation, this file conditionally appends driver directories to the build based on configuration symbols. Some directories are unconditional (`obj-y`), while others depend on subsystem options. For this subset, the key control point is `obj-$(CONFIG_DRM_ACCEL) += accel/`, which only descends into `drivers/accel/` when the compute acceleration framework is enabled.

## Dependencies
- kbuild evaluation machinery.
- Configuration symbols defined throughout the Kconfig tree.
- Per-subdirectory Makefiles that continue the build graph.

## Integration points
- Bridges global configuration into actual object compilation for every driver subsystem.
- Hands off to `drivers/accel/Makefile` when `CONFIG_DRM_ACCEL` is enabled.
- Also includes `drivers/crypto/` separately through `CONFIG_CRYPTO`, showing that the crypto files in this work item live under a different build root than the acceleration driver files.

## Risks
- Ordering mistakes can cause subtle init/build regressions because some subtrees expect prerequisites to be available earlier.
- The file’s breadth means even small edits can have system-wide compilation effects.
- Conditional omission of a directory can be hard to notice until a feature disappears from the build.

## Test/build signals
- The decisive signal for this subset is the gated inclusion of `accel/`.
- Build correctness is primarily validated by successful kbuild recursion and link completion across enabled subtrees.
- Comments embedded in the file are important maintenance signals; they capture historical ordering requirements that are not otherwise machine-checked.
