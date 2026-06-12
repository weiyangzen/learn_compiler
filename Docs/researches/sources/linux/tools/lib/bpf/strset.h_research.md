# Research: sources/linux/tools/lib/bpf/strset.h

## Purpose
Declares the internal libbpf string-set API used to build and query packed string data by offset.

## Important APIs/Data Structures
Declares opaque `struct strset`. Constructors and destructors are `strset__new` and `strset__free`. Data accessors are `strset__data` and `strset__data_size`. Lookup/mutation APIs are `strset__find_str` and `strset__add_str`.

## Control Flow
The header has no implementation logic, but its API implies a lifecycle: create with a maximum data size and optional initial blob, add or find strings, read packed data and size, then free.

## Dependencies
Includes `<stdbool.h>` and `<stddef.h>`. The implementation depends on libbpf hashmap internals, but callers only see the opaque type.

## Integration Points
Consumed by libbpf components that need to deduplicate strings while preserving a contiguous string table suitable for BTF/ELF-style offset references.

## Risks
Callers must treat returned data as owned by the set and invalid after mutation/free. The API returns negative errno-style values for failures and offsets for success, so callers must not assume offset zero means failure.

## Test/Build Signals
Build signal is successful inclusion without leaking implementation details. Behavioral validation comes through `strset.c` tests for construction, duplicate insertion, offset lookup, and data blob size.
