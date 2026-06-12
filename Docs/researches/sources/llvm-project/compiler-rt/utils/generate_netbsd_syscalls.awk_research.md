# Research: sources/llvm-project/compiler-rt/utils/generate_netbsd_syscalls.awk

## Purpose
Generates NetBSD syscall sanitizer interception code from `syscalls.master`.

## Important APIs/Data Structures
Uses arrays for syscall names, aliases, arguments, conditional preprocessor blocks, and parsed count; functions `usage`, `pcmd`, and large `syscall_body(syscall, mode)` dispatch.

## Control Flow
BEGIN validates a single `syscalls.master` input; parsing handles comments, conditions, multiline definitions, compat aliases, argument lists, and syscall numbers; END emits wrappers and specialized pre/post syscall bodies.

## Dependencies
Depends on AWK, a valid NetBSD `syscalls.master`, shell file tests, clang-format, and sanitizer syscall hook naming.

## Integration Points
Converts kernel ABI metadata into compiler-rt sanitizer syscall interception tables and hooks.

## Risks
The name-based dispatch is maintenance-heavy; new or reformatted syscalls can trigger `Unrecognized syscall` and abort.

## Test/Build Signals
Successful execution over `syscalls.master` emits formatted generated code; validation failures print usage or abort messages.
