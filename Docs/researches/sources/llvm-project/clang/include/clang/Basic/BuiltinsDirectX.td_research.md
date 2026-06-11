# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsDirectX.td

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsDirectX.td`
- Purpose: minimal TableGen entry for a DirectX-specific builtin surface currently containing one builtin.
- Important symbols/configuration: `DxDot2Add` is a plain `Builtin` with spelling `__builtin_dx_dot2add`, attributes `[NoThrow, Const]`, and prototype `float(_ExtVector<2, _Float16>, _ExtVector<2, _Float16>, float)`.
- Dependencies: includes [`BuiltinsBase.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td) for the base builtin schema and attribute definitions.
- Integration role: establishes the frontend declaration for a fused dot-product-style helper over two 2-lane half vectors plus an f32 accumulator/addend. As a plain `Builtin`, it does not advertise target `Features` in this file.
- Risks: with no documentation record, semantics beyond the signature are implicit. If lowering has target restrictions, they are not visible here.
- Study notes: useful as a contrast with AMDGPU and BPF tables: it shows the simplest structured builtin declaration possible when no custom typechecking, doc metadata, or feature gating is encoded in the record itself.
