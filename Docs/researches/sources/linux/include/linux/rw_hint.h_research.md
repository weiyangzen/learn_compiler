# Research: sources/linux/include/linux/rw_hint.h

## Purpose
This header maps UAPI write-lifetime hint values into a compact kernel enum used for block/storage write hints.

## Important APIs/Data Structures
`enum rw_hint` defines `WRITE_LIFE_NOT_SET`, `WRITE_LIFE_NONE`, `WRITE_LIFE_SHORT`, `WRITE_LIFE_MEDIUM`, `WRITE_LIFE_LONG`, `WRITE_LIFE_EXTREME`, and `WRITE_LIFE_HINT_NR`. The enum is marked `__packed`, and non-sparse builds assert that its size is one byte.

## Control Flow
There is no executable flow. Code stores or compares write-lifetime hints using this enum.

## Dependencies
The header depends on build-bug/static assertion support, compiler attributes, and `uapi/linux/fcntl.h` for `RWH_WRITE_LIFE_*` constants.

## Integration Points
VFS, block layer, and filesystems can use this enum to propagate write lifetime expectations from user-space fcntl/io hints to storage policy.

## Risks
The one-byte size is part of the intended storage contract; sparse ignores packed enum annotations, hence the guarded assertion. New hint values must remain compatible with UAPI values.

## Test/Build Signals
Compile with and without sparse (`__CHECKER__`). Build users that store the enum in structures, and test propagation of all UAPI write-life hint values.
