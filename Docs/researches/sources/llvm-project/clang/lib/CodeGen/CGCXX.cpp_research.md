# Research: sources/llvm-project/clang/lib/CodeGen/CGCXX.cpp

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCXX.cpp`
Purpose: selected C++ codegen routines for destructor aliasing, structor emission, and Apple kext virtual-call construction.

Important symbols/configuration:
- `CodeGenModule::TryEmitBaseDestructorAsAlias`:
  - Optimization that aliases a trivial base destructor to a unique primary base destructor when safe.
  - Rejects many cases: no alias option, `-O0`, ARM64EC, sanitizer-after-dtor, nontrivial bodies, vbase/VTT needs, field destructors, nonzero base offset, calling-conv mismatch, unsupported linkage/COFF weak alias cases.
- `EmitDefinitionAsAlias`: unconditional alias creation helper.
- `codegenCXXStructor`: arranges ABI signature, materializes function, generates body, then applies attributes.
- `getAddrAndTypeOfCXXStructor`: normalizes destructor variant selection, especially MS ABI complete-dtor to base-dtor aliasing.
- `BuildAppleKextVirtualCall` and destructor variant helpers: generate explicit vtable-indexed virtual calls for Apple kext ABI, including optional pointer authentication.

Dependencies:
- Relies on `CGCXXABI`, AST record layout/mangling, target and codegen options, vtable layout infrastructure, pointer auth support.

Integration role:
- Connects high-level C++ ABI rules to LLVM alias emission and function materialization.
- Apple kext path is a specialized ABI escape hatch layered on top of normal virtual dispatch machinery.

Risks:
- Destructor aliasing is linker/format-sensitive; many early exits exist to avoid broken symbol semantics.
- COFF, weak linkage, COMDAT, and `available_externally` cases are especially subtle.
- Apple kext virtual dispatch hardcodes vtable indexing behavior and must stay aligned with Itanium vtable layout.

Study notes:
- `TryEmitBaseDestructorAsAlias` is mostly a legality filter; the actual alias creation is straightforward once all ABI/linker constraints pass.
- The MS ABI destructor-variant normalization in `getAddrAndTypeOfCXXStructor` affects symbol identity before emission.
