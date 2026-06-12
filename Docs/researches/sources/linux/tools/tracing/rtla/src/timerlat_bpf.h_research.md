# Research: sources/linux/tools/tracing/rtla/src/timerlat_bpf.h

## Purpose
This header defines the timerlat BPF userspace API and shared summary-map field indexes. It also provides compile-time stubs when BPF skeleton support is unavailable.

## Important APIs/Data Structures
`enum summary_field` defines `SUMMARY_CURRENT`, `SUMMARY_MIN`, `SUMMARY_MAX`, `SUMMARY_COUNT`, `SUMMARY_SUM`, `SUMMARY_OVERFLOW`, and `SUMMARY_FIELD_N`. With `HAVE_BPF_SKEL`, it declares BPF init/attach/detach/destroy/wait/restart/map query/action-loading functions and `have_libbpf_support()`. Without skeleton support, it provides inline stubs that return failure and report no libbpf support.

## Control Flow
Consumers call the same API regardless of build configuration. In BPF-enabled builds, calls dispatch to `timerlat_bpf.c`; in non-BPF builds, inline stubs force tracefs fallback and reject BPF-only features.

## Dependencies
The header is guarded so userspace declarations are omitted for `__bpf__`; the BPF program still uses the shared enum. Userspace functions depend on `struct timerlat_params` being declared before use.

## Integration Points
`timerlat.c` uses `have_libbpf_support()` and BPF APIs for mode selection and action loading. `timerlat.bpf.c` uses `SUMMARY_FIELD_N` and summary field indexes to define map size and update semantics.

## Risks
The shared enum is an ABI between BPF maps and userspace queries; reordering fields breaks interpretation. Stubs must stay behaviorally consistent with tracefs fallback expectations. Include order matters for `struct timerlat_params` in userspace declarations.

## Test/Build Signals
Compilation in both BPF-enabled and BPF-disabled configurations validates the stub path. Runtime signals include tracefs fallback when `have_libbpf_support()` is false and successful BPF mode when true.
