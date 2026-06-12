# Research: sources/linux/tools/lib/bpf/bpf_prog_linfo.c

## Purpose
This file builds and queries a `bpf_prog_linfo` helper object that maps BPF instruction offsets or JITed addresses back to `struct bpf_line_info` records returned by `BPF_OBJ_GET_INFO_BY_FD`.

## Important APIs/Data Structures
- Private `struct bpf_prog_linfo` stores copied raw line info, copied raw JITed line info, per-JIT-function line counts, function start indexes, total counts, and record sizes.
- Public lifecycle: `bpf_prog_linfo__new()` and `bpf_prog_linfo__free()`.
- Lookup APIs: `bpf_prog_linfo__lfind_addr_func()` for JITed address/function index and `bpf_prog_linfo__lfind()` for xlated instruction offset.
- Internal `dissect_jited_func()` partitions JITed line info by kernel symbol function ranges.

## Control Flow
1. Constructor validates line-info presence and minimum record size, allocates state, and copies xlated line info out of kernel-provided user pointers.
2. If complete JIT metadata is available, it copies JITed line info and allocates per-function index/count arrays.
3. `dissect_jited_func()` requires the first JITed line address to match the first ksym address, then scans increasing addresses to find each function start and line count.
4. Lookup by JITed address validates function index/skip, scans that function's JITed line records until the first address greater than the query, and returns the previous line record.
5. Lookup by instruction offset similarly scans xlated line records and returns the previous matching record.

## Dependencies
- Kernel UAPI `struct bpf_prog_info` and `struct bpf_line_info` from `<linux/bpf.h>`.
- libbpf public/internal headers for declarations, errno helpers, and API export context.
- Caller must supply a populated `bpf_prog_info` whose pointer-valued fields reference accessible user memory.

## Integration Points
- Higher-level libbpf/perf tooling can use this to display source line information for BPF programs and JITed code addresses.
- Public prototypes are declared in `libbpf.h`, not in this file.
- Usually fed by `bpf_prog_get_info_by_fd()` from `bpf.c` after allocating buffers for line info fields.

## Risks
- Constructor trusts kernel-reported counts/record sizes enough to multiply into `__u64` byte sizes, but `malloc()` takes `size_t`; very large values can overflow on 32-bit userspace.
- Error exits collapse allocation, validation, and dissection failures into `errno = EINVAL` except initial allocation cases.
- Pointer fields in `bpf_prog_info` are cast through `(void *)(long)`, so invalid or stale buffers crash or copy garbage.
- Lookup functions assume sorted line info records.

## Test/Build Signals
- Unit tests should synthesize `bpf_prog_info` with xlated-only and JITed metadata, including invalid function boundaries and skip values.
- Runtime integration tests can compare returned line info against known BPF object line records after loading a program with BTF line info.
- Build signal: links with libbpf and exports functions declared in `libbpf.h`.
