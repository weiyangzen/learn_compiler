# Research: sources/llvm-project/clang/include/clang/Basic/HLSLIntrinsics.td

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/HLSLIntrinsics.td`
- Purpose: TableGen schema for HLSL intrinsic overload generation, documentation emission, and builtin alias/inline wrapper generation.
- Important symbols/configuration: foundational classes include `HLSLType`, `HLSLArgType`, `HLSLReturnType`, `VectorType`, `Varying`, `VaryingElemType`, `VaryingShape`, `ShaderModel`, `MatDim`, and `HLSLBuiltin`. Key codegen knobs are `Builtin`, `DetailFunc`, `Body`, `Args`, `ReturnType`, `ParamNames`, `IsConstexpr`, `IsConvergent`, varying type/shape expansion, and `Availability`.
- Dependencies: consumed by the `HLSLEmitter` backend to generate `hlsl_alias_intrinsics_gen.inc` and `hlsl_inline_intrinsics_gen.inc`; emitted APIs wrap Clang builtins like `__builtin_elementwise_*` and HLSL-specific builtins.
- Integration role: this file is effectively the declarative standard library surface for HLSL builtins in Clang. It encodes overload sets, shader-model gating, 16-bit availability rules, documentation comments, and whether an intrinsic lowers via alias, helper call, or literal inline body.
- Risks: it is easy to create inconsistent overload spaces. `VaryingTypes`, scalar/vector/matrix flags, and return-shape rules must agree or generated overloads become nonsensical. `Availability`, `Is16Bit`, and `IsConditionally16Bit` interact subtly with shader model 6.2 behavior. Inline `Body` strings are untyped snippets and bypass some structural checking.
- Study notes: read the file in layers: type system primitives, overload-generation helpers, then actual intrinsic definitions. The intrinsic section mixes pure aliases, detail-helper wrappers, and constexpr inline definitions, which indicates three distinct implementation strategies.
