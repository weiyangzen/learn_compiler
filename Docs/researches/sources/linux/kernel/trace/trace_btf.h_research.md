# Research: sources/linux/kernel/trace/trace_btf.h

## Purpose
`trace_btf.h` declares the BTF helper interface implemented by `trace_btf.c` for tracing components.

## Important APIs/Data Structures
- `btf_find_func_proto(const char *func_name, struct btf **btf_p)` returns a function prototype BTF type and an owned BTF reference.
- `btf_get_func_param(const struct btf_type *func_proto, s32 *nr)` returns parameter metadata and count.
- `btf_find_struct_member(struct btf *btf, const struct btf_type *type, const char *member_name, u32 *anon_offset)` finds direct or anonymous nested members.

## Control Flow
This header has no runtime control flow. It provides prototypes so tracing sources can call the BTF lookup implementation without depending on its internal anonymous-stack search details.

## Dependencies
The only direct dependency is `<linux/btf.h>`, which supplies `struct btf`, `struct btf_type`, `struct btf_param`, and `struct btf_member`.

## Integration Points
- Used by trace/probe code that needs BTF metadata for kernel functions or data structures.
- The header is intentionally small and keeps ownership/error semantics in the C implementation comments.

## Risks
- Callers must know that `btf_find_func_proto()` returns an owned BTF reference and that `btf_find_struct_member()` may return error pointers.
- There is no include guard in this small header, so repeated inclusion relies on prototype idempotence rather than guard protection.

## Test/Build Signals
- Compile users with BTF enabled to ensure prototype and type visibility.
- Static analysis should check callers handle `NULL`, `ERR_PTR`, and BTF reference release paths correctly.
