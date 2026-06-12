# Research: sources/linux/tools/lib/bpf/btf_dump.c

## Purpose

`btf_dump.c` converts BTF type metadata into C declarations and typed data initializers. It is the libbpf component that lets callers print a compilable C view of BTF types, emit individual type declarations, and render raw bytes according to a BTF type. The implementation handles C syntax ordering, forward declarations, duplicate names, anonymous types, bitfields, enum sizing, packed structs, pointer-size differences, and zero-suppressed typed data output.

## Important APIs/Data Structures

- Public constructors and destructors: `btf_dump__new()` and `btf_dump__free()`.
- Public emitters: `btf_dump__dump_type()`, `btf_dump__emit_type_decl()`, and `btf_dump__dump_type_data()`.
- `struct btf_dump` stores the active BTF object, callback printer, pointer size, per-type state arrays, cached names, declaration stacks, emission queues, duplicate-name hashmaps, and transient typed-data state.
- `struct btf_dump_type_aux_state` tracks topological ordering, emission state, whether a forward declaration was already emitted, name resolution, and external references.
- `struct btf_dump_data` stores typed data rendering options such as compact output, name skipping, zero emission, string emission, indentation, recursion depth, and array/char-array flags.
- `struct id_stack` is a local view into the reusable declaration stack used while converting BTF declaration chains into C syntax.

## Control Flow

`btf_dump__new()` validates options and a printer callback, initializes pointer size, creates the type-name and identifier-name hashmaps, and calls `btf_dump_resize()`. Resizing grows per-type state and cached-name arrays, marks VOID as already handled, and scans newly visible BTF records with `btf_dump_mark_referenced()` to identify anonymous enums that are not embedded in other types.

`btf_dump__dump_type()` first topologically orders the requested type and dependencies with `btf_dump_order_type()`. The ordering logic distinguishes strong dependencies that require full definitions from weak pointer-mediated dependencies that can use forward declarations. It detects unsatisfiable cycles, queues named structs/unions/enums/FWDs/typedefs, and then emits each queued type through `btf_dump_emit_type()`.

Type emission is split between high-level dependency handling and low-level C declaration rendering. `btf_dump_emit_type()` decides when to emit forward declarations, typedef definitions, or full struct/union/enum bodies. `btf_dump_emit_type_decl()` builds a BTF type-chain stack, while `btf_dump_emit_type_chain()` consumes the stack in C syntax order, handling pointers, arrays, function prototypes, modifiers, type tags, anonymous definitions, and field names.

Typed data dumping starts in `btf_dump__dump_type_data()`, creates a transient `struct btf_dump_data`, then delegates to `btf_dump_dump_type_data()`. That path checks bounds and zero suppression, optionally emits a type cast and field name, strips modifiers/typedefs, and dispatches to kind-specific renderers for ints, floats, pointers, arrays, structs/unions, enums, VARs, and DATASECs.

## Dependencies

This file depends on libbpf BTF helpers from `btf.h` and `libbpf_internal.h`, Linux BTF definitions, endian and integer definitions, allocation helpers, error helpers, and the local generic hashmap from `hashmap.h`. It calls BTF APIs such as `btf__type_by_id()`, `btf__type_cnt()`, `btf__name_by_offset()`, `btf__pointer_size()`, `btf__align_of()`, and `btf__resolve_size()`.

## Integration Points

The callback-based printer makes this file usable by bpftool-style generators, skeleton/header emitters, and diagnostics that need BTF-to-C output without owning the destination buffer. The typed data path integrates with consumers that have raw memory and want BTF-aware display. The duplicate-name handling uses the local hashmap implementation, and the type traversal assumptions must stay aligned with BTF kind encodings and libbpf's BTF accessor helpers.

## Risks

C declaration synthesis is sensitive to recursive types, anonymous structs/unions/enums, function pointers, arrays, and modifier placement; small ordering changes can create uncompilable output. Bitfield and typed-data paths rely on byte order, alignment, resolved sizes, and bounds checks, so packed or partial data can expose portability bugs. Duplicate-name caches own allocated strings and must stay synchronized with `last_id` growth. `btf_dump_type_data_check_zero()` has a suspicious comparison against `ENODATA` without a minus sign in the struct/union path, which could affect zero suppression for nested aggregate members.

## Test/Build Signals

Build signals include successful libbpf compilation with this file and `hashmap.c`, plus warnings-free builds across little- and big-endian configurations. Useful runtime signals are selftests or tools that dump BTF headers, compile the generated C, cover recursive structs, typedef cycles, function pointers, enum64 values, type tags, packed structs, bitfields, anonymous enums, and typed data with compact/zero/string options.
