# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsPPC.def

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsPPC.def`
This is the PowerPC builtin database and the most structurally complex `.def` file in the set. It supports ordinary builtins, target-gated builtins, and a parallel custom builtin system for MMA/paired-vector operations that require special type checking or lowering.

Important symbols/configuration:
- Macro layer:
  - `BUILTIN`
  - `TARGET_BUILTIN`
  - `CUSTOM_BUILTIN`
  - `UNALIASED_CUSTOM_BUILTIN`
  - `UNALIASED_CUSTOM_MMA_BUILTIN`
- The custom builtin comment documents its mini type language: `i`, `V`, `W`, `C`, `*`, plus accumulation flag.
- Compatibility logic:
  - Fallback definition of `TARGET_BUILTIN` to `BUILTIN`
  - GCC-compat undef section for renamed builtins
- Feature strings are extensive: `altivec`, `vsx`, `power8-vector`, `power9-vector`, `power10-vector`, `mma`, `paired-vector-memops`, `htm`, `float128`, `future-vector`, and ISA-version flags.

Dependencies/integration role:
- This file is both a builtin registry and a specification for custom semantic/codegen handling.
- Standard builtins cover scalar PPC instructions, memory barriers, atomics, floating-point control, Altivec/VSX vector ops, HTM, BCD, crypto, float128 helpers, and AMO ops.
- Custom builtins define MMA and future-vector operations whose types are too target-specific for normal prototype strings.

Risks:
- Macro complexity is the main maintenance risk; a consumer must define the right macro set for the intended pass.
- Custom builtin type descriptors are compact but opaque; a mismatch between descriptor interpretation and lowering would be subtle.
- Many entries are target-version gated, and some “future” features coexist with shipped ones, so availability policy is easy to regress.
- The file itself admits incompleteness and some placeholder typing (`__builtin_altivec_vaddcuw`), which is a visible quality caveat.

Study notes:
- Read the macro definitions and comments first; otherwise the MMA section is not understandable.
- The file is really three databases in one: scalar PPC, Altivec/VSX vector builtins, and custom MMA/future-vector builtins.
- The generated positive/negative MMA variants via `UNALIASED_CUSTOM_MMA_BUILTIN` are a key deduplication pattern.
