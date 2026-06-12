# Research: sources/linux/tools/perf/util/build-id.h

## Purpose
Declares build-id constants, data type, and APIs for perf session metadata and build-id cache management.

## Important APIs/data structures
- `BUILD_ID_SIZE`, `BUILD_ID_MIN_SIZE`, `SBUILD_ID_SIZE`, and `SBUILD_ID_MIN_SIZE` define binary/string id sizes.
- `struct build_id` stores id bytes and actual size.
- Declares formatting, reading, DSO filename, session table, cache list/add/remove, and cache configuration functions.

## Control flow
No executable flow except inline `build_id_cache__add_s()` forwarding to the extended API with default names.

## Dependencies
Includes perf `machine.h`, `tool.h`, and Linux types; forward-declares DSO, feature fd, namespace, and strlist types.

## Integration points
Shared by many perf symbol/session/cache users that need build-id metadata or cache paths.

## Risks
Header exposes many cache APIs with ownership conventions such as returned allocated strings. Size constants assume SHA-1 max and MD5/UUID/GUID minimum compatibility.

## Test/build signals
Compile-time signal is broad inclusion without circular type dependencies. Runtime tests belong to `build-id.c` cache and session behavior.
