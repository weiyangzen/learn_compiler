# Research: sources/gcc/libiberty/dyn-string.c

## Purpose
Implements a small dynamically resized, NUL-terminated string abstraction used by GCC-era utilities that predate more modern container code.

## Important APIs/Data Structures
Core APIs are `dyn_string_init`, `dyn_string_new`, `dyn_string_delete`, `dyn_string_release`, `dyn_string_resize`, copy/insert/prepend/append helpers, `dyn_string_substring`, and `dyn_string_eq`. The main data structure is `struct dyn_string` with buffer pointer `s`, current `length`, and `allocated` capacity.

## Control Flow
Most mutators first call `dyn_string_resize`, which grows capacity by powers of two, then shift/copy bytes and update `length`. Some programmer errors are treated as fatal with `abort`, such as self-copy/self-insert or invalid substring bounds.

## Dependencies
Depends on `libiberty.h`, `dyn-string.h`, and standard `string.h`/`stdlib.h`. Allocation strategy changes when `RETURN_ON_ALLOCATION_FAILURE` is defined.

## Integration Points
This is a general utility layer for callers that want a mutable string object without manually managing capacity. `dyn_string_release` is specifically designed to hand ownership of the backing buffer to outside code.

## Risks
Insertion and prepend operations are O(n) because they shift existing bytes. API contracts are sharp-edged: several invalid uses abort the process, and allocation-failure behavior differs by build configuration.

## Test/Build Signals
The file has no embedded tests. Successful use depends on callers respecting ownership and bounds contracts, and on consistent `RETURN_ON_ALLOCATION_FAILURE` expectations across the build.
