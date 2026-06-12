# Research: sources/linux/tools/testing/selftests/bpf/trace_helpers.h

## Purpose
`trace_helpers.h` declares symbol, trace pipe, uprobe-offset, build-id, and traceable-function helper APIs for BPF tracing selftests.

## Important APIs/data structures
It defines architecture-specific `SYS_PREFIX`, alignment macros, `struct ksym`, `struct ksyms`, comparator typedefs, and declarations for kallsyms loading/searching, trace pipe reading, uprobe/relative offset resolution, build-id reading, and filtered symbol/address collection.

## Control flow
The header itself has no runtime flow. Its macros select syscall symbol prefixes at compile time based on target architecture.

## Dependencies
It includes libbpf for BPF constants such as build-id size and shared types. Consumers rely on the implementation in `trace_helpers.c` and on Linux tracing/procfs facilities at runtime.

## Integration points
Tracing selftests include this header to resolve kernel symbols, user-space offsets, and traceable function lists. `test_progs.h` includes it, so these declarations are broadly reachable by prog tests.

## Risks
`SYS_PREFIX` is architecture-specific and can become stale as syscall symbol naming changes. `struct ksyms` exposes internal allocation fields, so callers must use the provided free helper to avoid leaks. The alignment macros are generic and may collide if included after other headers with similar names.

## Test/build signals
Compilation validates architecture macros and declarations. Runtime signals are produced by callers that load symbols, attach probes, or read build IDs.
