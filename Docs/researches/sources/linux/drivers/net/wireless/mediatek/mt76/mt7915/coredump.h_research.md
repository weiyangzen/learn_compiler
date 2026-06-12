# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/coredump.h

## Purpose
This header defines the MT7915 coredump wire format, memory-region descriptors, and public coredump APIs. It also provides no-op inline stubs when devcoredump support is disabled.

## Important APIs/data structures
- `struct trace` stores a firmware trace ID and timestamp.
- `struct mt7915_coredump` is the packed fixed coredump header/body with magic, length, GUID, timestamps, kernel/firmware strings, device ID, firmware state, trace/task/context/call-stack data, and trailing memory data.
- `struct mt7915_coredump_mem` wraps optional memory dump bytes.
- `struct mt7915_mem_hdr` and `struct mt7915_mem_region` describe firmware memory captures.
- Public APIs include `mt7915_coredump_get_mem_layout()`, `mt7915_coredump_new()`, `mt7915_coredump_submit()`, `mt7915_coredump_register()`, and `mt7915_coredump_unregister()`.

## Control flow
When `CONFIG_DEV_COREDUMP` is enabled, callers link to the real implementations in `coredump.c`. Otherwise, the inline fallbacks return neutral values: no layout, no crash data, and success for submit/register, while unregister does nothing. This lets reset/init code call coredump APIs unconditionally.

## Dependencies
The header includes `mt7915.h` for driver structures, firmware-version length, and chip/device context. It depends on Linux packed-structure conventions, `guid_t`, and the devcoredump configuration symbol.

## Integration points
`init.c` uses register/unregister hooks, while `mac.c` uses coredump creation/submission during firmware reset or dump work. `coredump.c` uses the structure definitions to build the submitted buffer. `Makefile` relies on the stub split so `coredump.o` is optional.

## Risks
The packed dump format is an ABI-like diagnostic artifact; changing field order or sizes can break dump parsers. Stubs hide disabled coredump support by returning success, so test coverage must verify both configured and unconfigured behavior. The header exposes memory layout APIs only under devcoredump, so callers must tolerate `NULL`.

## Test/build signals
Build should succeed with both `CONFIG_DEV_COREDUMP` enabled and disabled. Runtime signals with coredump enabled are valid dump layout selection and submitted dump contents; with it disabled, reset paths should still compile and run without attempting allocation or submission.
