# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/coredump.h

## Purpose
This header defines MT7996 coredump on-disk/in-memory structures and provides real or stub coredump helper declarations depending on `CONFIG_DEV_COREDUMP`.

## Important APIs/Data Structures
Important structures are `mt7996_coredump`, `mt7996_coredump_mem`, `mt7996_mem_hdr`, and `mt7996_mem_region`. Public APIs include `mt7996_coredump_get_mem_layout()`, `mt7996_coredump_new()`, `mt7996_coredump_submit()`, `mt7996_coredump_register()`, and `mt7996_coredump_unregister()`, with stubbed no-op/null variants when coredump is disabled.

## Control Flow
The header has no direct runtime control flow. The conditional compilation path controls whether callers link against real coredump support or compile to no-op behavior.

## Dependencies
It includes `mt7996.h` for `struct mt7996_dev` and related driver types. It depends on devcoredump configuration and kernel GUID/flexible-array conventions through included headers.

## Integration Points
MT7996 crash/recovery code can call these helpers unconditionally and rely on stubs when `CONFIG_DEV_COREDUMP` is disabled. The coredump payload format is consumed by userspace devcoredump readers.

## Risks
The packed dump structure is externally visible through devcoredump, so field changes can break tooling. Stub behavior returns success for submit/register when disabled, so callers must not assume a dump was actually produced.

## Test/Build Signals
Build both with and without `CONFIG_DEV_COREDUMP`. Runtime signals in enabled builds include correctly sized coredump payloads; disabled builds should proceed without unresolved symbols or crash handling side effects.
