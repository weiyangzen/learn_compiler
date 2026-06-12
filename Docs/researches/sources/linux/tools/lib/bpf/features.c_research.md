# Research: sources/linux/tools/lib/bpf/features.c

## Purpose

`features.c` detects kernel support for libbpf-relevant BPF and BTF features. Each probe issues a minimal BPF syscall, raw BTF load, helper call, link creation, or syscall check, then caches the result so higher-level loading and attachment code can choose compatible behavior.

## Important APIs/Data Structures

- `feat_supported(struct kern_feature_cache *cache, enum kern_feature_id feat_id)` is the central public query.
- `probe_fd(int fd)` closes a successful FD and returns a boolean-like support result.
- `feature_probe_fn` is the common signature for feature probe functions.
- `feature_cache` is the process-global cache used when callers do not provide a custom `struct kern_feature_cache`.
- `feature_probes[__FEAT_CNT]` maps feature IDs to human-readable descriptions and probe functions.

## Control Flow

`feat_supported()` picks a caller-supplied cache or the global cache, checks whether the requested feature is unknown, runs the matching probe with the cache's token FD, and stores `FEAT_SUPPORTED` or `FEAT_MISSING` using `READ_ONCE()`/`WRITE_ONCE()`. Negative probe errors are logged and cached as missing.

Most probes create a tiny map, program, BTF blob, or link object exercising one kernel field or feature. Examples include program names, global data, BTF FUNC/FUNC_GLOBAL/DATASEC/FLOAT/DECL_TAG/TYPE_TAG/ENUM64/layout records, mmapable array maps, expected attach type, `bpf_probe_read_kernel()`, program-map binding, module BTF info fields, perf links, multi-uprobe links, attach cookies, `__arg_ctx`, question-mark DATASEC names, full-range LDIMM64 offsets, and the `uprobe()` syscall.

Token-aware probes populate `token_fd` and `BPF_F_TOKEN_FD` where supported, allowing capability checks in restricted-token contexts. The multi-uprobe probe performs an additional PID-filtering sanity check so libbpf does not choose a link mode whose early kernel behavior was semantically wrong for later attachment use.

## Dependencies

The file depends on BPF syscall wrappers and option structs from `bpf.h`, BPF instruction macros from Linux filter headers, BTF encoding macros from libbpf headers, logging/error helpers from `libbpf_internal.h`, and feature/cache definitions from surrounding libbpf internals. Some feature entries reference probe helpers defined outside this file, such as memory accounting and syscall wrapper probes.

## Integration Points

Feature checks gate libbpf loader decisions, BTF emission choices, map/program creation behavior, link attach strategy, and compatibility fallbacks. The cache object lets callers isolate results by token FD, while the global cache provides inexpensive repeated queries for normal process-wide use.

## Risks

Probe results are kernel- and permission-dependent: a failure due to resource limits, policy, token restrictions, verifier changes, or unexpected log text can be cached as missing. Some probes intentionally rely on exact error classes such as `-EBADF`, `-EINVAL`, or verifier log substrings. The global cache is simple and does not distinguish environments beyond the optional custom cache. Probe programs must remain minimal but valid across kernels.

## Test/Build Signals

Build signals include successful compilation against current BPF headers and availability of all referenced feature IDs and external probe helpers. Runtime signals include libbpf selftests across old and new kernels, with and without BPF tokens, and checks that each feature flips to supported only on kernels that actually accept the corresponding BPF/BTF operation.
