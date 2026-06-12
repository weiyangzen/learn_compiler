# Research: sources/gcc/libgo/runtime/env_posix.c

## Purpose
This runtime helper implements `runtime_getenv` by searching the Go runtime’s captured environment slice rather than calling libc directly.

## Important APIs/Data Structures
The key APIs are `runtime_getenv`, `runtime_get_envs`, and `runtime_findnull`. The function works over a `Slice` of `String` values from the runtime and returns a `String` pointing into the matching `KEY=value` entry.

## Control Flow
The function computes the key length, fetches the runtime environment slice, then scans each string looking for a prefix match followed by `=`. On the first match it returns a substring view of the value portion; otherwise it returns a zero-length nil `String`.

## Dependencies
It depends on runtime headers and the slice/string ABI from libgo. The direct includes are "runtime.h", "array.h", "arch.h".

## Integration Points
This is part of the runtime’s environment-access path and feeds higher-level Go packages that need getenv semantics while staying consistent with runtime-initialized argument/environment state.

## Risks
The function returns views into existing environment storage rather than copies, so correctness depends on the backing storage remaining valid. It is also an O(n) linear scan through all environment entries for every lookup.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
