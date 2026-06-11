# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsBPF.td

Source group: `group-006208-2d10a96a1458`
Grouped report: `Docs/researches/groups/group-006208-2d10a96a1458_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsBPF.td`
- Purpose: Defines `llvm.bpf.*` intrinsics for packet access, BTF/CO-RE style type preservation, passthrough/compare helpers, and synthesized GEP+load/store operations.
- Important symbols:
  - `let TargetPrefix = "bpf"` scopes names.
  - Packet-load builtins: `int_bpf_load_byte`, `int_bpf_load_half`, `int_bpf_load_word`.
  - Metadata/preservation intrinsics: `int_bpf_preserve_field_info`, `int_bpf_btf_type_id`, `int_bpf_preserve_type_info`, `int_bpf_preserve_enum_value`.
  - Generic helpers: `int_bpf_passthrough`, `int_bpf_compare`.
  - `int_bpf_getelementptr_and_load` / `..._store` are the most structurally rich: they accept GEP base pointer plus encoded load/store modifiers and `llvm_vararg_ty` indices.
- Dependencies/configuration:
  - Uses `ClangBuiltin` links for all frontend-visible entry points.
  - Immediate constraints are important: preserve-field uses `ImmArg<1>`, while the GEP+mem intrinsics require volatility, atomic order, syncscope, alignment, and inbounds flags to be compile-time constants.
  - Memory/effect annotations are selective: packet loads are `IntrReadMem`; preservation helpers are `IntrNoMem`; synthesized GEP+load/store add `IntrNoCallback`, `IntrNoFree`, `IntrWillReturn`, `NoCapture`.
- Integration role:
  - Encodes BPF-specific semantic hooks that normal LLVM IR cannot preserve cleanly, especially BTF/type-relocation information and verifier-sensitive memory access patterns.
  - The GEP+load/store intrinsics look designed to carry structured addressing plus memory-operation metadata through optimization as a single opaque operation.
- Risks:
  - The GEP+load/store intrinsics are easy to misuse because many semantics are packed into small immediate integers; wrong atomic-order/syncscope/alignment encoding would silently distort lowering.
  - `llvm_any_ty` / `llvm_anyint_ty` overloading increases flexibility but makes caller-side type selection part of correctness.
  - Preservation intrinsics are marked `IntrNoMem`, so their meaning is informational; dropping or mis-lowering them would hurt debug/BTF/CO-RE behavior rather than ordinary computation.
- Study notes:
  - The file is small but semantically dense; the two GEP intrinsics and the BTF-preservation group are the main pieces worth tracing into users and lowering.
  - Compare the attribute sets: they reveal which intrinsics are intended as true memory operations versus metadata carriers.
