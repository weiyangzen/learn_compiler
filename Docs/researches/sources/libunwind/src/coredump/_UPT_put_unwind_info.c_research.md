# Research: sources/libunwind/src/coredump/_UPT_put_unwind_info.c

## Purpose
Releases unwind-info blobs returned through coredump/UPT proc-info lookups when those blobs were heap-copied.

## Important APIs/Data Structures
Exports `_UCD_put_unwind_info(unw_addr_space_t, unw_proc_info_t *, void *)`. It only uses the `unwind_info` pointer inside `unw_proc_info_t`.

## Control Flow
If `pi->unwind_info` is null, the function returns immediately. Otherwise it frees the memory and clears the pointer.

## Dependencies
Depends on `_UCD_lib.h` and `_UCD_internal.h` for basic libunwind and libc definitions.

## Integration Points
Registered in `_UCD_accessors` as `.put_unwind_info`. It pairs specifically with `_UCD_find_proc_info()`’s IA-64 branch, which duplicates kernel unwind info so callers can always free it safely.

## Risks
The implementation assumes ownership transfer semantics: only heap-allocated unwind-info should reach this function. If future code passes borrowed pointers, this becomes a double-free hazard.

## Test/Build Signals
Useful runtime signals are repeated proc-info lookups with no leaks or use-after-free errors, especially on paths that allocate copied unwind blobs.
