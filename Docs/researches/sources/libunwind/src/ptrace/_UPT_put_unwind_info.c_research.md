# Research: sources/libunwind/src/ptrace/_UPT_put_unwind_info.c

## Purpose
Releases unwind-info blobs owned by the ptrace backend when procedure-info lookup returned heap-allocated unwind data.

## Important APIs/Data Structures
Only API is `_UPT_put_unwind_info(unw_addr_space_t as, unw_proc_info_t *pi, void *arg)`. Important field is `pi->unwind_info`.

## Control Flow
If `pi->unwind_info` is null, it returns immediately. Otherwise it frees the buffer and clears the field.

## Dependencies
Depends on `_UPT_internal.h` and on the ownership convention established by `_UPT_find_proc_info()`.

## Integration Points
Installed in `_UPT_accessors` so generic libunwind code can release ptrace-owned unwind data uniformly.

## Risks
Risk is ownership mismatch: freeing non-heap memory here would be invalid, but the function itself cannot distinguish ownership.

## Test/Build Signals
Build signal is tiny; runtime signal is no leaks or invalid frees after repeated remote procedure-info lookups.
