# Research: sources/llvm-project/libcxx/include/__filesystem/perms.h

## Purpose
This header defines filesystem permission bits and bitmask operators.

## Important APIs/Data Structures
`enum class perms : unsigned` includes POSIX-style owner/group/others read, write, exec bits; aggregate masks; setuid/setgid/sticky bits; `mask`; and `unknown`. Inline bitwise operators and compound assignments are provided.

## Control Flow
There is no runtime logic beyond bitwise casts. A comment documents Windows mapping to a readonly flag and always-set executable bit.

## Dependencies
It depends only on `<__config>`.

## Integration Points
`file_status`, `directory_entry`, and `permissions` operations use this enum for status reporting and permission updates.

## Risks
Cross-platform semantics differ, especially on Windows. `unknown` is outside the normal permission mask and must not be treated as ordinary permission bits.

## Test/Build Signals
Tests should cover bitmask operations, status permission reporting, permission modification on supported platforms, Windows readonly mapping, and handling of `perms::unknown`.
