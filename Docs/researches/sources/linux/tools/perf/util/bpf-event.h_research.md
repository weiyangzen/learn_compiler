# Research: sources/linux/tools/perf/util/bpf-event.h

## Purpose
Declares BPF event handling interfaces and data containers used by perf's BPF symbolization and metadata support.

## Important APIs/Data Structures
`struct bpf_metadata` stores a metadata event plus synthesized program-name strings. `struct bpf_prog_info_node` stores linearized BPF program info, optional metadata, and an rbtree node for `perf_env`. `struct btf_node` stores raw BTF blobs by id. Public APIs are conditionally available with `HAVE_LIBBPF_SUPPORT`; otherwise inline stubs return success/no-op behavior.

## Control Flow
The header uses conditional compilation. With libbpf support it exposes real functions; without it, the same call sites compile but BPF event handling is disabled.

## Dependencies
It depends on Linux compiler/rbtree headers, fd array helpers, stdio, and forward declarations for perf session/machine/env/event types. Real implementations require libbpf support through the `.c` file.

## Integration Points
Perf event processing calls `machine__process_bpf()`. Recording setup calls `evlist__add_bpf_sb_event()`. Reporting code can use `__bpf_event__print_bpf_prog_info()` and env-stored nodes for annotation.

## Risks
Stub behavior can hide missing BPF support at build time by returning success. Callers that require BPF metadata must check build capabilities or resulting env data rather than only function return codes.

## Test/Build Signals
Build should be tested both with and without `HAVE_LIBBPF_SUPPORT`. Runtime signals with support include BPF sideband events populating env structures; without support, BPF event code should compile and remain inert.
