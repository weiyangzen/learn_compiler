# Research: sources/linux/include/drm/drm_privacy_screen_machine.h

## Purpose
`drm_privacy_screen_machine.h` declares static machine lookup support that maps privacy-screen consumers to provider devices when firmware or bus topology cannot describe the relationship directly.

## Important APIs/Data Structures
`struct drm_privacy_screen_lookup` contains a list link, optional consumer device ID, optional connector ID, and provider device name. APIs are `drm_privacy_screen_lookup_add()`, `drm_privacy_screen_lookup_remove()`, and platform init/exit helpers.

## Control Flow
Machine-specific code adds lookup entries before consumers request privacy screens. Consumers can then match by device and connector name, with `NULL` fields acting as wildcards. On supported builds, init/exit hooks install or remove predefined lookup tables; otherwise they are stubs.

## Dependencies
The header depends on Linux list handling and compile-time `CONFIG_DRM_PRIVACY_SCREEN` plus `CONFIG_X86` for platform lookup initialization.

## Integration Points
Lookup entries connect the consumer API in `drm_privacy_screen_consumer.h` to provider registrations from `drm_privacy_screen_driver.h`.

## Risks
String-based matching is fragile: provider names, connector names, or device names changing can break lookup. Wildcards can overmatch if entries are too broad. Stale lookup entries after provider removal can cause failed acquisition paths.

## Test/Build Signals
Build coverage should include x86/privacy enabled and disabled stub paths. Runtime checks should validate exact and wildcard matching, add/remove lifecycle, and provider-name mismatches.
