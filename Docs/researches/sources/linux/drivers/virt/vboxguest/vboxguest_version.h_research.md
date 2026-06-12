# Research: sources/linux/drivers/virt/vboxguest/vboxguest_version.h

## Purpose

`vboxguest_version.h` centralizes the VirtualBox guest additions version constants reported to the host. The host can use these fields to infer guest capability support and compatibility with out-of-tree VirtualBox guest additions behavior.

## Important APIs/Data Structures

- `VBG_VERSION_MAJOR`, `VBG_VERSION_MINOR`, and `VBG_VERSION_BUILD` define the semantic version fields.
- `VBG_SVN_REV` reports the VirtualBox source revision.
- `VBG_VERSION_STRING` provides the printable version string.
- These constants are consumed by `vbg_report_guest_info()` in `vboxguest_core.c` when filling `struct vmmdev_guest_info2`.

## Control Flow

There is no executable control flow in this header. The values are compiled into guest-info requests sent during `vbg_core_init()`. The core sends version 2 and version 1 guest info requests in host-compatible order, using these constants in the version 2 request.

## Dependencies

The header has only include guards and preprocessor constants. It is semantically tied to `vmmdev.h` request layouts and to host expectations about VirtualBox additions version numbering.

## Integration Points

- Included by `vboxguest_core.c`.
- The version string is copied into the guest info name field.
- Version constants participate in host-side feature and compatibility decisions.

## Risks

- Incorrect version values can advertise unsupported behavior or hide available behavior from the host.
- The file comment explicitly notes that values need synchronization with upstream VirtualBox versioning when porting new features.
- Because these constants influence host policy, changing them is not only cosmetic.

## Test/Build Signals

Build validation is basic preprocessor inclusion. Runtime validation is visible when the driver reports guest info during initialization and the host accepts the reported version. Host logs or VirtualBox management tools can confirm the advertised additions version.
