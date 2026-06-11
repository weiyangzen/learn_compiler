# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-invalid-type-identity.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-invalid-type-identity.cpp`
Purpose: validates that `std::type_identity` has the required shape for typed allocator recognition. Important symbols: `INVALID_TYPE_IDENTITY_VERSION` variants redefining `type_identity` as non-template, wrong-arity template, enum, or aliases, plus typed `operator new/delete` templates using `TYPE_IDENTITY(T)`. Dependencies/integration: typed allocation recognition depends on library shape, similar to `<compare>` tests; some invalid alias forms degrade into less polished generic operator diagnostics. Risks/study notes: shows the extension is intentionally coupled to a very specific standard-library name and form.
