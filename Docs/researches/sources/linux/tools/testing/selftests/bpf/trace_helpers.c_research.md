# Research: sources/linux/tools/testing/selftests/bpf/trace_helpers.c

## Purpose
`trace_helpers.c` implements tracing-oriented utilities for BPF selftests: loading and searching kernel symbols, resolving uprobe and relative offsets, reading ELF build IDs, consuming trace_pipe, and collecting traceable kernel/user function symbols or addresses.

## Important APIs/data structures
The file manages a global cached `struct ksyms *ksyms` guarded by `ksyms_mutex`. Public APIs include `load_kallsyms()`, `load_kallsyms_local()`, `load_kallsyms_custom_local()`, `ksym_search()`, `ksym_get_addr()`, local/custom variants, `kallsyms_find()`, `get_uprobe_offset()`, `get_rel_offset()`, `read_build_id()`, `read_trace_pipe_iter()`, `read_trace_pipe()`, `bpf_get_ksyms()`, and `bpf_get_addrs()`.

## Control flow
Kallsyms loading reads `/proc/kallsyms`, stores nonzero-address symbols, and sorts by address or caller-provided comparator. Address search uses binary search and returns the nearest prior symbol for address lookup. Offset helpers prefer `PROCMAP_QUERY` ioctl when available and fall back to parsing `/proc/self/maps`; PPC64 ABIv2 adjusts uprobe offsets past global-entry stubs. `read_build_id()` walks ELF program headers for `PT_NOTE` and parses GNU build-id notes. Trace collection reads tracefs/debugfs available filter functions, filters unsafe/duplicate entries, and returns symbol names or addresses.

## Dependencies
It depends on libelf/GELF, libbpf internal hashmap/memory helpers, tracefs/debugfs files, `/proc/kallsyms`, `/proc/self/maps`, optional `PROCMAP_QUERY`, Linux perf/fs headers, and `bpf_util.h`.

## Integration points
Many tracing, kprobe, uprobe, fentry/fexit, and attach-many selftests use these helpers to resolve symbols and offsets. Build-id and uprobe offset helpers connect user binaries to BPF uprobe attach APIs.

## Risks
Kernel symbol visibility can be restricted by `kptr_restrict` or permissions. The symbol search and filtering logic assumes available filter function formats. `read_trace_pipe_iter()` has a subtle precedence bug shape in `while ((n = getline(&buf, &buflen, fp) >= 0) || errno == EAGAIN)`, making `n` a boolean rather than byte count. Optional procmap support changes behavior across kernels. Filtering trace targets is heuristic and must track kernel functions unsafe for fprobe attachment.

## Test/build signals
Build requires libelf and libbpf internals. Runtime success is visible through resolved nonzero addresses, valid build-id lengths, trace pipe output, and nonempty symbol/address arrays. Callers typically convert failures into skips for unsupported or restricted tracing environments.
