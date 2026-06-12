# Research: sources/linux/include/uapi/cxl/features.h

## Purpose
This header defines UAPI payloads for CXL mailbox feature commands. It describes the Get Supported Features, Get Feature, and Set Feature command layouts for CXL r3.2 feature discovery and configuration.

## Important APIs and Data Structures
`__uapi_uuid_t` is a 16-byte UUID representation, remapped to `uuid_t` inside the kernel after a size assertion. `struct cxl_mbox_get_sup_feats_in` carries requested byte count and starting feature index. `struct cxl_feat_entry` describes one feature by UUID, id, get/set payload sizes, flags, versions, set-command effects, and reserved bytes. `struct cxl_mbox_get_sup_feats_out` returns a counted flexible array of feature entries.

`struct cxl_mbox_get_feat_in` selects a feature by UUID plus offset, byte count, and current/default/saved selection. `struct cxl_mbox_set_feat_in` contains a header with UUID, flags, offset, version, reserved bytes, and a flexible feature-data payload. Enums define get selection values and set feature transfer phases. Macros define command effects and feature flags.

## Control Flow
There is no executable flow. The layout uses packed structs and flexible arrays to match mailbox payload bytes. Feature operations follow a command sequence: discover supported entries, issue get requests for selected UUIDs and offsets, and issue set requests with transfer flags for full or segmented updates.

## Dependencies
The header includes `linux/types.h` for fixed-width and little-endian UAPI types. In kernel builds it also includes `linux/uuid.h`. It uses common kernel macros such as `BIT`, `GENMASK`, `__struct_group`, `__counted_by_le`, and packing attributes as part of the included type/compiler environment.

## Integration Points
These payloads integrate with the CXL subsystem mailbox command path and userspace tooling that manages CXL device features. They are spec-driven and map directly to CXL r3.2 command tables, so firmware, kernel mailbox validation, and userspace decoders must agree on layout and reserved-zero behavior.

## Risks
Packed layout and UUID alignment are critical. The header warns that `__uapi_uuid_t` alignment can vary by compiler, so UUID fields must be placed at aligned offsets or in packed structures. Reserved fields must be zeroed for forward compatibility. Endianness is explicit for multi-byte values; userspace that treats them as native-endian on big-endian systems would misinterpret payloads.

## Test and Build Signals
Signals include CXL UAPI header builds, mailbox command unit tests, CXL device/emulator tests for feature enumeration and get/set payloads, endian-aware structure layout checks, and userspace tool compilation against installed headers.
