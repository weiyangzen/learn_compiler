# Research: sources/linux/drivers/message/Makefile

## Purpose
This Makefile connects the message-driver directory to the Fusion MPT subdirectory when Fusion support is enabled.

## Important APIs and Data Structures
- `obj-$(CONFIG_FUSION) += fusion/` is the only build rule in the file.
- `CONFIG_FUSION` is defined by `drivers/message/fusion/Kconfig`.

## Control Flow
Kbuild descends into `drivers/message/fusion/` when `CONFIG_FUSION` is enabled. Because `CONFIG_FUSION` is a boolean menu symbol, the subdirectory is either included or omitted; individual Fusion modules are selected inside the subdirectory Makefile.

## Dependencies
- Depends on the Fusion MPT Kconfig menu and the kernel build system.
- The subdirectory contains the actual Fusion driver objects and protocol headers.

## Integration Points
- Provides the top-level build hook for all Fusion Message Passing Technology drivers under `drivers/message/fusion`.
- Used by kernel builds that include `drivers/message` from the parent driver Makefile.

## Risks
- If `CONFIG_FUSION` is disabled, all nested Fusion options are skipped regardless of individual module expectations.
- Any rename of the Fusion subdirectory or menu symbol must be reflected here.

## Test and Build Signals
- With `CONFIG_FUSION=y`, Kbuild should evaluate the Fusion subdirectory Makefile.
- With `CONFIG_FUSION=n`, no Fusion MPT objects should be built from this subtree.
