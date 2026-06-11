# Research: sources/llvm-project/clang/include/clang/AST/GlobalDecl.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/GlobalDecl.h`
- Purpose: defines `GlobalDecl`, a compact key for “what global entity is being named/emitted”, including constructors/destructors, GPU kernel references, dynamic-init stubs, and plain functions/variables.
- Important symbols: `Value` is a `PointerIntPair<const Decl *, 3>` holding the decl plus ctor/dtor/kernel/stub discriminator; `MultiVersionIndex` tracks function multiversion variants separately. Supporting enums are `DynamicInitKind` and `KernelReferenceKind`.
- Dependencies/configuration: depends on many declaration classes and attributes (`CUDAGlobalAttr`, `DeviceKernelAttr`, OpenMP/OpenACC/ObjC decls). `DenseMapInfo<GlobalDecl>` allows use as a hash key.
- Integration role: this is a cross-cutting ABI/codegen identifier used by mangling, parent-local-entity lookup, name generation, and emission decisions. The comment names external maintenance points that must be updated when a new `GlobalDecl` flavor is added.
- Risks: semantic overloading is dense; the same integer bits mean ctor kind, dtor kind, kernel reference kind, or dynamic-init kind depending on the `Decl` subclass. `getAsOpaquePtr()` omits `MultiVersionIndex`, while equality includes it, so opaque-pointer round-tripping is intentionally lossy for that field.
- Study notes: understand `GlobalDecl` as “decl + ABI flavor”. The invariants around constructors, destructors, and kernels explain why plain `Decl*` is insufficient for mangling/emission.
