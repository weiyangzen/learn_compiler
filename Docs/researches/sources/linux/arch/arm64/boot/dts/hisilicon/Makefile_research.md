# Research: sources/linux/arch/arm64/boot/dts/hisilicon/Makefile

## Purpose
This Makefile registers ARM64 HiSilicon device-tree blobs to be built when `CONFIG_ARCH_HISI` is enabled. It is a small vendor build manifest for DTS outputs.

## Important APIs/data structures
The file uses standard Kbuild variable accumulation:

- Seven `dtb-$(CONFIG_ARCH_HISI) += ...` assignments.

The listed outputs are:

- `hi3660-hikey960.dtb`
- `hi3670-hikey970.dtb`
- `hi3798cv200-poplar.dtb`
- `hi6220-hikey.dtb`
- `hip05-d02.dtb`
- `hip06-d03.dtb`
- `hip07-d05.dtb`

There are no pattern rules, helper variables, overlays, or subdirectories.

## Control flow
Kbuild evaluates the file declaratively:

1. If `CONFIG_ARCH_HISI` is enabled, each `dtb-$(...) +=` line appends a DTB target to the `dtb-y` expansion.
2. The ARM64 DT build then compiles those DTS sources into DTB artifacts.

There is no branching beyond the Kconfig-gated variable expansion.

## Dependencies
- Depends on Kbuild’s `dtb-*` conventions.
- Depends on `CONFIG_ARCH_HISI`.
- Depends on the corresponding DTS source files existing under the same vendor subtree.

## Integration points
- Included by the parent ARM64 DTS build system.
- Feeds DTB targets into `make dtbs` or equivalent kernel build invocations.
- Ties HiSilicon board support enablement directly to `CONFIG_ARCH_HISI`.

## Risks
- A stale DTB name or missing DTS file would fail the DT build.
- The file is manual and flat, so additions can drift from actual supported boards if not kept in sync.
- No overlays or composition variables exist here, so each board artifact must be listed explicitly.

## Test/build signals
- Strong signal: `make dtbs` with `CONFIG_ARCH_HISI=y` will immediately confirm whether each listed target resolves.
- The file is short and simple, reducing syntax risk.
- No file-local comments describe support level or board status beyond the DTB names.
