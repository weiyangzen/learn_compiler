# Research: sources/linux/drivers/usb/typec/altmodes/Kconfig

## Purpose
This Kconfig file defines USB Type-C Alternate Mode driver options for DisplayPort, NVIDIA VirtualLink-style altmode support, and Thunderbolt3.

## Important APIs/Data Structures
- `config TYPEC_DP_ALTMODE`: DisplayPort Alternate Mode driver, depends on `DRM`.
- `config TYPEC_NVIDIA_ALTMODE`: NVIDIA Alternate Mode driver, depends on `TYPEC_DP_ALTMODE` because it delegates to DisplayPort handling.
- `config TYPEC_TBT_ALTMODE`: Thunderbolt3 Alternate Mode driver.
- Help text specifies expected module names: `typec_displayport`, `typec_nvidia`, and `typec_thunderbolt`.

## Control Flow
Kconfig presents these symbols inside the alternate-mode menu. Enabled symbols are consumed by the altmodes Makefile to build the corresponding modules.

## Dependencies
- Depends on the parent Type-C Kconfig sourcing this file under `if TYPEC`.
- DisplayPort depends on DRM because the driver emits DRM connector hotplug notifications.
- NVIDIA depends on DisplayPort altmode support because it calls the DP probe/remove helpers.

## Integration Points
- `altmodes/Makefile` maps these symbols to `displayport.o`, `nvidia.o`, and `thunderbolt.o` composite modules.
- The symbols guard `displayport.h` fallback stubs and NVIDIA delegation behavior.

## Risks
- Incorrect dependencies can produce link failures, especially NVIDIA without DP helper symbols.
- Module-name help text must match Makefile output to avoid user confusion.
- Thunderbolt has no explicit dependency here beyond Type-C menu reachability; missing lower-level APIs would show as compile failures.

## Test/Build Signals
- Configuration tests should verify DP is hidden without DRM and NVIDIA is hidden without DP.
- Build should produce the advertised modules for `=m` selections.
