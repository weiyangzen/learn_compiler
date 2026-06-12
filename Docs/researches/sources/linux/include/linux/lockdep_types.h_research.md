# Research: sources/linux/include/linux/lockdep_types.h

## Purpose
Defines lockdep's core data types, class keys, wait/lock type enums, class metadata, lock maps, held-lock records, and optional statistics structures.

## Important APIs/Data Structures
Important enums are `enum lockdep_wait_type` and `enum lockdep_lock_type`. Key structures under `CONFIG_LOCKDEP` include `struct lockdep_subclass_key`, `struct lock_class_key`, `struct lock_class`, `struct lockdep_map`, `struct pin_cookie`, and `struct held_lock`; lockstat adds `struct lock_time` and `struct lock_class_stats`. Without lockdep, `lock_class_key`, `lockdep_map`, and `pin_cookie` are empty.

## Control Flow
The header has no runtime functions except lockstat declarations. Its control is preprocessor-driven: enabled lockdep builds allocate rich metadata, disabled builds erase most storage overhead.

## Dependencies
Includes `linux/types.h`. Several structure fields depend on configuration symbols such as `CONFIG_LOCKDEP`, `CONFIG_LOCK_STAT`, and `CONFIG_PROVE_RAW_LOCK_NESTING`.

## Integration Points
Embedded by lock implementations through `struct lockdep_map` and static or dynamic `struct lock_class_key`. It feeds the APIs declared in `lockdep.h`.

## Risks
Bitfield widths and key limits are core invariants: `MAX_LOCKDEP_KEYS_BITS`, class index size, chain hashing, and subclass counts must stay consistent with lockdep implementation. Empty structs in non-lockdep builds can hide accidental state dependencies.

## Test/Build Signals
Build matrix should cover lockdep on/off and lockstat on/off. Runtime signals include correct class assignment, held-lock stack tracking, and statistics collection where enabled.
