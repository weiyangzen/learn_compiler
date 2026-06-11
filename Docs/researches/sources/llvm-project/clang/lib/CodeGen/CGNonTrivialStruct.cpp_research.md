# Research: sources/llvm-project/clang/lib/CodeGen/CGNonTrivialStruct.cpp

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGNonTrivialStruct.cpp`
- Purpose: synthesizes helper functions for non-trivial C structs in Clang codegen: default construction, destruction, copy/move construction, and copy/move assignment, including nested arrays/records and ARC/pointer-auth cases.
- Important symbols: structural visitors (`StructVisitor`, `CopyStructVisitor`), mangling builders (`GenFuncNameBase`, `GenUnaryFuncName`, `GenBinaryFuncName`, `GenDefaultInitializeFuncName`, `GenDestructorFuncName`), function emitters (`GenDestructor`, `GenDefaultInitialize`, `GenCopyConstructor`, `GenMoveConstructor`, `GenCopyAssignment`, `GenMoveAssignment`), and public entry points such as `callCStructDestructor`, `callCStructCopyConstructor`, and `getNonTrivialCStruct*`.
- Dependencies/integration: uses AST `NonTrivialTypeVisitor` categories, `CodeGenFunction` ARC/pointer-auth helpers, ABI function arrangement via `CGFunctionInfo`, and LLVM IRBuilder for generated loops, loads/stores, `memcpy`, and `memset`. These helpers are materialized as hidden `linkonce_odr` functions with a `void(i8**...)`-style lowered ABI.
- Risks: function names are structural, not nominal, so correctness depends on the mangling fully encoding relevant layout/qualifier details; volatile trivial fields and bit-fields are handled fieldwise, not coalesced; conflicting preexisting functions with the same name but wrong type trigger diagnostics; C++-destructor cases are treated as unreachable in this C-struct path.
- Study notes: the key optimization is `flushTrivialFields`, which coalesces contiguous trivial regions into bulk copies; nontrivial pieces fall back to per-field logic or recursive calls to other synthesized helpers, making this file mostly a visitor-driven lowering framework rather than ad hoc per-operation code.
