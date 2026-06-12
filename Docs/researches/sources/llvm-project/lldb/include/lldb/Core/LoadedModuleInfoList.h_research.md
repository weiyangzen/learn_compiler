# Research: sources/llvm-project/lldb/include/lldb/Core/LoadedModuleInfoList.h

## Purpose
`LoadedModuleInfoList.h` defines a small container for module load metadata typically reported by a dynamic loader or remote process. It records optional module name, base address, dynamic section address, and link-map address.

## Important APIs/Data Structures
`LoadedModuleInfoList::LoadedModuleInfo` tracks which fields are present through `m_has[e_num]`. Setters mark presence for name, base, link map, and dynamic address. Getters copy out values and return whether the field was present. `m_base_is_offset` distinguishes an absolute base from an offset but is only meaningful when base is present. The outer list exposes `add`, `clear`, public `m_list`, and a top-level `m_link_map`.

## Control Flow
Producers create `LoadedModuleInfo` entries, set whichever fields are available, and append them to `LoadedModuleInfoList`. Consumers inspect `has_info` or use getters to avoid treating default invalid addresses as real data.

## Dependencies
The file depends on LLDB address typedefs/constants and standard string/vector/assert.

## Integration Points
Dynamic loader implementations and platform/process plugins can use this as an exchange format for loaded images before resolving them into `ModuleSpec` or `Module` instances.

## Risks
The outer container exposes `m_list` publicly, so callers can bypass `add`. Equality compares name/base/link-map/dynamic and presence flags but not `m_base_is_offset`, which may matter to some loaders.

## Test/Build Signals
Tests should cover each optional field, base-is-offset presence behavior, equality with different presence flags, and clear/add list operations. Build signals are mostly typedef availability for `lldb::addr_t`.
