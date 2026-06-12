# Research: sources/linux/drivers/fwctl/bnxt/Makefile

## Purpose
- Builds the Broadcom bnxt fwctl provider when `CONFIG_FWCTL_BNXT` is enabled.
- Maps the single provider translation unit into the `bnxt_fwctl` module/composite object.

## Important APIs/Data Structures
- `obj-$(CONFIG_FWCTL_BNXT) += bnxt_fwctl.o` is the kbuild entry point.
- `bnxt_fwctl-y += main.o` names the provider source.

## Control Flow
- There is no runtime control flow in this file.
- During kbuild, the provider object is compiled and linked only for enabled bnxt fwctl configurations.

## Dependencies
- Depends on `FWCTL_BNXT`, which itself depends on the bnxt base driver.
- Assumes `main.c` imports the `FWCTL` namespace and can see bnxt auxiliary APIs.

## Integration Points
- Connects the provider implementation to the fwctl build graph.
- Keeps provider naming aligned with the module description and auxiliary driver name.

## Risks
- A stale composite-object name would produce missing module output even if the source is valid.
- Build-only files like this are easy to miss in source renames.

## Test/Build Signals
- Enabling `CONFIG_FWCTL_BNXT=m` should produce `bnxt_fwctl.ko`.
- Link errors around `fwctl_*` or bnxt symbols indicate dependency or namespace issues.
