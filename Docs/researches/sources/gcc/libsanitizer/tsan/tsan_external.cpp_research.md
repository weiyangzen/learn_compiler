# Research: sources/gcc/libsanitizer/tsan/tsan_external.cpp

## Purpose
Implements TSan’s external tagging interface, allowing external runtimes or languages to classify objects and memory accesses with custom tags that appear in reports.

## Important APIs/Data Structures
- `struct TagData { const char *object_type; const char *header; }`
- Global tag table `registered_tags` and `used_tags`.
- Query helpers: `GetObjectTypeFromTag`, `GetReportHeaderFromTag`, `TagFromShadowStackFrame`.
- Exported interfaces: `__tsan_external_register_tag`, `__tsan_external_register_header`, `__tsan_external_assign_tag`, `__tsan_external_read`, `__tsan_external_write`.
- Internal helpers `PushTag`, `PopTag`, `ExternalAccess`.

## Control Flow
External code first registers a tag, optionally overrides its report header, and may assign that tag to allocator-owned blocks. Read/write hooks then synthesize a tagged access by optionally entering the caller frame, pushing a fake frame representing the tag, performing `MemoryAccess`, and popping the tag frame again. Report-generation code later maps tags back to object-type strings and headers.

## Dependencies
Depends on TSan runtime state, memory access machinery, allocator metadata, libignore filtering, and pointer-auth stripping helpers on supported platforms.

## Integration Points
This is the bridge for non-C/C++ runtimes such as Swift or other external clients that need richer report labeling without changing core shadow metadata layout.

## Risks
Tag storage is bounded by `kExternalTagMax`, and tag lookup is intentionally defensive against corruption. The fake-frame encoding used for per-access tags is clever but tightly coupled to trace interpretation; changes in trace handling must preserve that contract.

## Test/Build Signals
Built into non-Go TSan runtimes. Functional signals come from external-runtime tests that register tags, annotate accesses, and verify that reports surface the custom object type and header.
