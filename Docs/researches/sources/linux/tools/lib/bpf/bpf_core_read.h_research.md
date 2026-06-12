# Research: sources/linux/tools/lib/bpf/bpf_core_read.h

## Purpose
This header provides BPF CO-RE read, bitfield, type, field, and enum relocation macros for BPF C programs. It lets programs read kernel data structures in a way libbpf can relocate against target-kernel BTF at load time.

## Important APIs/Data Structures
- Relocation kind enums: `bpf_field_info_kind`, `bpf_type_id_kind`, `bpf_type_info_kind`, and `bpf_enum_value_kind`.
- Field/type/enum macros: `bpf_core_field_exists`, `bpf_core_field_size`, `bpf_core_field_offset`, `bpf_core_type_id_local`, `bpf_core_type_id_kernel`, `bpf_core_type_exists`, `bpf_core_type_matches`, `bpf_core_type_size`, `bpf_core_enum_value_exists`, and `bpf_core_enum_value`.
- Read macros: `bpf_core_read`, `bpf_core_read_user`, string variants, `BPF_CORE_READ*`, `BPF_PROBE_READ*`, and `_INTO` variants.
- Bitfield macros: `BPF_CORE_READ_BITFIELD_PROBED`, `BPF_CORE_READ_BITFIELD`, and `BPF_CORE_WRITE_BITFIELD`.
- Variadic macro machinery supports up to nine field-accessor steps for pointer chasing.

## Control Flow
- CO-RE read macros wrap `__builtin_preserve_access_index()` and BPF probe-read helpers so the compiler emits relocation metadata.
- Bitfield macros ask compiler builtins for byte offset/size, signedness, and shifts, then load/extract or update the field.
- Pointer-chasing macros recursively read intermediate pointers into a temporary and then read the final field.
- Type/field/enum query macros emit BTF relocations that libbpf resolves during object load.

## Dependencies
- Includes `bpf_helpers.h` for BPF helper declarations and macro utilities.
- Requires compiler support for BPF CO-RE builtins, primarily Clang and newer GCC paths handled by macro conditionals.
- Requires target-kernel or module BTF for relocatable kernel types.

## Integration Points
- Included by BPF programs using libbpf CO-RE.
- Consumed by libbpf's object loader through emitted `.BTF.ext` relocation records.
- Works with `bpf_tracing.h` register access macros that provide `_CORE` variants.

## Risks
- Source types for CO-RE user reads still need kernel/UAPI BTF; arbitrary user-defined types are not relocatable.
- Variadic reader macros support a bounded number of accessors; deeper chains fail at compile time or expand incorrectly.
- Compiler differences between Clang and GCC require separate reference macros, so new compiler versions can expose edge cases.
- Direct bitfield reads require program types/verifier contexts that allow direct memory access; otherwise probed variants are needed.

## Test/Build Signals
- Build tests should compile BPF programs with Clang and supported GCC versions, using representative field/type/enum relocations.
- Runtime tests should load CO-RE programs against kernels with changed field offsets, missing fields, enum differences, and bitfield layout changes.
- Loader-side success is visible through resolved CO-RE relocations and verifier acceptance.
