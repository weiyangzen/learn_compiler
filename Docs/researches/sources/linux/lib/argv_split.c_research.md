# Research: sources/linux/lib/argv_split.c

## Purpose
`argv_split.c` provides a small kernel helper that splits a whitespace-delimited string into a NULL-terminated argv-style array and a matching free helper.

## Important APIs/Data Structures
- `argv_split(gfp_t gfp, const char *str, int *argcp)` allocates and returns a `char **` vector of tokens split on `isspace()` characters.
- `argv_free(char **argv)` frees both the copied string buffer and pointer array.
- `count_argc()` is the internal first pass that counts nonempty whitespace-separated tokens.
- The allocated pointer array stores the backing string pointer one slot before the returned `argv_ret`, which is why `argv_free()` decrements `argv` before freeing.

## Control Flow
`argv_split()` first copies the input string with `kstrndup()` to avoid races with concurrently changing source text. It counts arguments in the copy, allocates `argc + 2` pointers, stores the backing string in the hidden first slot, then walks the copy replacing whitespace with NUL bytes and recording token starts after whitespace runs. It writes a final NULL terminator and optionally returns the argument count.

`argv_free()` expects a pointer returned by `argv_split()`, backs up one element, frees the stored backing string, and then frees the pointer array.

## Dependencies
- Includes kernel ctype, string, slab allocation, export, and GFP definitions.
- Uses `isspace()`, `kstrndup()`, `kmalloc_array()`, `kfree()`, and `EXPORT_SYMBOL`.
- The maximum copied input length is bounded by `KMALLOC_MAX_SIZE - 1`.

## Integration Points
- Listed in `lib-y` in `sources/linux/lib/Makefile`, making it generally available to built-in kernel code.
- Exported symbols allow modules and subsystems to parse simple whitespace command strings without quote processing.
- Common consumers are sysctl-like or module-like text command handlers that need argv form.

## Risks
- There is deliberately no quote or escape handling; callers must not use it for shell-compatible parsing.
- `argv_free()` must only be called on successful `argv_split()` results; arbitrary `char **` arrays lack the hidden backing-string slot.
- Empty or all-whitespace strings return a valid vector with `argc == 0` and a NULL first visible entry.
- Source copying prevents many concurrent modification issues, but extremely large strings are truncated by the allocation bound.

## Test/Build Signals
- Build signal: `argv_split.o` is part of `lib-y` and exports both helpers.
- Unit-style signals: inputs with leading/trailing/multiple whitespace produce the expected `argc` and NULL terminator; all whitespace yields zero args; allocation failures clean up the copied string.
- Integration signal: callers can free results with `argv_free()` without leaks or double-free reports under allocator debugging.

