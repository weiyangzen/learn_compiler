# Research: sources/linux/drivers/usb/typec/altmodes/Makefile

## Purpose
This Makefile maps Type-C alternate-mode Kconfig symbols to their module objects. It builds DisplayPort, NVIDIA, and Thunderbolt alternate-mode drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_TYPEC_DP_ALTMODE) += typec_displayport.o` with `typec_displayport-y := displayport.o`.
- `obj-$(CONFIG_TYPEC_NVIDIA_ALTMODE) += typec_nvidia.o` with `typec_nvidia-y := nvidia.o`.
- `obj-$(CONFIG_TYPEC_TBT_ALTMODE) += typec_thunderbolt.o` with `typec_thunderbolt-y := thunderbolt.o`.

## Control Flow
Kbuild includes each composite object only when its configuration symbol is enabled. The `*-y` assignments define which source file is linked into each module.

## Dependencies
- Depends on symbols from `altmodes/Kconfig`.
- Depends on the presence of `displayport.c`, `nvidia.c`, and `thunderbolt.c` in the same directory.

## Integration Points
- Parent Type-C Makefile recurses into `altmodes/` when `CONFIG_TYPEC` is enabled.
- Module names align with Kconfig help and typec altmode driver names.

## Risks
- Mismatched module object names can break autoload expectations.
- NVIDIA must continue to depend on DP support at Kconfig level because its object calls DP helpers.

## Test/Build Signals
- Build with each altmode set to `m` should emit the expected `.ko` module.
- Build with all disabled should leave this directory with no altmode module outputs.
