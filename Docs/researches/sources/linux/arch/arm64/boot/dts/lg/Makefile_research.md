# Research: sources/linux/arch/arm64/boot/dts/lg/Makefile

## Purpose
This Makefile lists the ARM64 LG1K device-tree blobs built for the LG vendor subtree. It is a minimal Kbuild manifest for two reference boards.

## Important APIs/data structures
The file contains two target registrations:

- `dtb-$(CONFIG_ARCH_LG1K) += lg1312-ref.dtb`
- `dtb-$(CONFIG_ARCH_LG1K) += lg1313-ref.dtb`

No helper variables, overlays, or subdirectories are defined.

## Control flow
The control flow is pure Kbuild expansion:

1. When `CONFIG_ARCH_LG1K` is enabled, both DTBs are appended to the DT build target list.
2. The top-level DT build compiles those outputs from their DTS sources.

## Dependencies
- Kbuild `dtb-*` infrastructure.
- `CONFIG_ARCH_LG1K`.
- Matching DTS source files for `lg1312-ref` and `lg1313-ref`.

## Integration points
- Included from the ARM64 DTS build hierarchy.
- Connects LG1K platform enablement to concrete DTB artifacts produced by `make dtbs`.

## Risks
- Because the file is very small, the main risk is drift between listed DTB names and actual DTS filenames.
- Any future overlays or board combinations would require extending the manifest pattern; nothing here supports them yet.

## Test/build signals
- Build validation is straightforward: enabling `CONFIG_ARCH_LG1K` and building DTBs should produce exactly these two outputs.
- The file’s simplicity makes syntax problems unlikely and easy to spot.
