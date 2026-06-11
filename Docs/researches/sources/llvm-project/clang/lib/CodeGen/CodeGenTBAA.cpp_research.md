# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenTBAA.cpp

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenTBAA.cpp`
- Purpose: implements Clang’s TBAA policy and metadata construction for LLVM loads/stores/memcpy-like operations.
- Important symbols/configuration: `getRoot()` distinguishes C vs C++ trees; `getChar()` defines the omnipotent alias class; `getAnyPtr()` builds pointer-depth alias hierarchies when `PointerTBAA` is enabled; `TypeHasMayAlias()` honors `MayAliasAttr`; `getTypeInfo()` and `getAccessInfo()` compute scalar/base access metadata; `CollectFields()` and `getTBAAStructInfo()` build struct-path metadata; `getAccessTagInfo()` emits final access tags. Behavior changes with `OptimizationLevel`, `RelaxedAliasing`, `PointerTBAA`, `StructPathTBAA`, and `NewStructPathTBAA`.
- Dependencies: AST type/layout APIs, ABI/CXX ABI helpers, record layout, mangling, target info, LLVM metadata builders, and `CodeGenTypes` for record layout and canonical names.
- Integration role: supplies `CodeGenModule`/`CodeGenFunction` with alias metadata used to decorate memory instructions, enabling LLVM alias analysis and optimizations while encoding Clang’s language-specific aliasing rules.
- Risks: aliasing policy is intentionally conservative in many hard cases (member pointers, unnamed records, unions, flexible arrays, virtual bases), so precision can be lost. The comments document standard-driven compromises, especially around pointer “similar type” logic and signedness. Incorrect relaxation here can produce miscompiles.
- Study notes: read the builtins/pointer/record paths in `getTypeInfoHelper()` first; they encode most policy. Then inspect `CollectFields()` vs `getBaseTypeInfoHelper()` to see the difference between memcpy struct metadata and base/access tag metadata.
