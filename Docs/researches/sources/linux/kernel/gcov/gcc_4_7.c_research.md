# Research: sources/linux/kernel/gcov/gcc_4_7.c

## Purpose
Implements the GCC 4.7-and-newer gcov data backend. It mirrors GCC's generated profiling structures closely enough for the kernel to reset, merge, duplicate, and serialize coverage counters without exposing GCC-version-specific layout to generic gcov code.

## Important APIs/data structures
Local GCC-compatible structures include `struct gcov_ctr_info`, `struct gcov_fn_info`, and `struct gcov_info`. Compile-time constants adapt to GCC counter counts and the GCC 12 unit-size/checksum format change. Public backend functions implement filename/version iteration, list linking, module ownership checks, reset/add/dup/free operations, and `convert_to_gcda()`.

## Control flow
GCC-generated constructor code registers each `gcov_info` through `gcc_base.c`, which calls `gcov_info_link()` here. The backend stores records in the singly linked `gcov_info_head` list. Reset walks every function and active counter type, zeroing values. Duplication copies the metadata, filename, function entries, and counter arrays. Serialization writes the gcda header, then one function record followed by records for each active counter type.

## Dependencies
Depends on GCC's generated layout, `gcov_type` and tags from `gcov.h`, `within_module()`, and kernel allocation helpers. The active counter set is inferred from non-null merge function pointers in `info->merge[]`.

## Integration points
`fs.c` consumes only the opaque `gcov_info` API, while `gcc_base.c` handles compiler-generated registration symbols. `gcov_link` exposes `.gcno` object-tree links for userspace gcov.

## Risks
Layout compatibility is sensitive to compiler version; the file has explicit branches for GCC 10, 12, 14, and 15 behavior. `gcov_info_is_compatible()` only compares `stamp`, so incompatible layouts with matching stamps would merge incorrectly. Counter iteration assumes active counter ordering matches GCC's trailing array layout.

## Test/build signals
Build coverage depends on GCC gcov configuration and compiler version macros. Runtime signals are a printed version magic from registration, valid debugfs gcda output, successful reset/merge behavior, and gcov userspace accepting generated records.
