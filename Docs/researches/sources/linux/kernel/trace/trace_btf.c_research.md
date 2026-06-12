# Research: sources/linux/kernel/trace/trace_btf.c

## Purpose
`trace_btf.c` provides small BTF lookup helpers used by tracing code that needs function prototypes or struct member metadata.

## Important APIs/Data Structures
- `btf_find_func_proto()` finds a named `BTF_KIND_FUNC`, follows it to its `BTF_KIND_FUNC_PROTO`, and returns the proto type with a referenced `struct btf`.
- `btf_get_func_param()` returns the parameter array and count for a function prototype.
- `btf_find_struct_member()` searches a struct or union type for a named member, including members nested in anonymous structs/unions.
- `struct btf_anon_stack` stores pending anonymous member type IDs and accumulated offsets.

## Control Flow
`btf_find_func_proto()` uses `bpf_find_btf_id()` to find a function by name, validates the function type, follows its `type` field to the prototype, and releases the BTF reference on malformed data. `btf_get_func_param()` validates the type and returns the inline parameter array when the vlen count is nonzero. `btf_find_struct_member()` allocates a small stack, scans direct members by name, pushes anonymous aggregate members up to `BTF_ANON_STACK_MAX`, and retries depth-first until it finds a match or exhausts candidates.

## Dependencies
The file depends on core BTF APIs from `<linux/btf.h>`, BPF BTF ID lookup, string comparison, and slab allocation helpers.

## Integration Points
- Declared by `trace_btf.h` for tracing probe code that wants BTF-assisted argument or field discovery.
- Returned `struct btf *` ownership from `btf_find_func_proto()` is transferred to the caller, which must call `btf_put()`.
- `btf_find_struct_member()` returns raw BTF member metadata and an optional anonymous aggregate offset for callers computing field locations.

## Risks
- Anonymous nesting is capped at 16 pending entries; deeper aggregate graphs will not be fully searched.
- `btf_find_struct_member()` returns `ERR_PTR(-ENOMEM)` or `ERR_PTR(-EINVAL)` for allocation and type errors, so callers must distinguish errors from `NULL` not-found.
- BTF type references must remain valid only while the caller holds the returned BTF reference.

## Test/Build Signals
- Build requires BTF and BPF BTF lookup symbols.
- Unit-style tests should cover normal function lookup, missing functions, malformed non-prototype results, zero-parameter prototypes, direct fields, anonymous nested fields, and invalid non-struct input.
- Leak checks should verify `btf_find_func_proto()` callers release the returned BTF object.
