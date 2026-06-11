# Research: sources/llvm-project/clang/test/AST/ast-dump-record-definition-data-json.cpp

Source group: `group-005027-eb5f774b3519`
Grouped report: `Docs/researches/groups/group-005027-eb5f774b3519_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-record-definition-data-json.cpp`

Purpose: regression test for `clang -ast-dump=json` on `CXXRecordDecl` definition metadata. It checks that JSON output includes the right `definitionData` booleans and nested implicit declarations for representative C++17 record shapes.

Important configuration: the `RUN` line uses `%clang_cc1 -triple x86_64-unknown-unknown -fclang-abi-compat=7.0 -std=c++17 -ast-dump=json` piped to `FileCheck`. The ABI-compat flag matters because mangled names and some ABI-sensitive details in lambda support code are part of the checked JSON.

Important symbols: `f()` creates a non-generic lambda and a generic lambda, exercising JSON emission of implicit lambda class records, templated `operator()`, conversion operators, `__invoke`, and destructors. The named structs are arranged as property toggles: `CanPassInRegisters`/`CantPassInRegisters`, `IsEmpty`/`IsNotEmpty`, `IsAggregate`/`IsNotAggregate`, `IsStandardLayout`/`IsNotStandardLayout`, `IsTriviallyCopyable`/`IsNotTriviallyCopyable`, `IsPOD`/`IsNotPOD`, `IsTrivial`/`IsNotTrivial`, `IsPolymorphic`/`IsNotPolymorphic`, `IsAbstract`/`IsNotAbstract`, `IsLiteral`/`IsNotLiteral`, `HasUserDeclaredConstructor`/`HasNoUserDeclaredConstructor`, `HasConstexprNonCopyMoveConstructor`/`HasNoConstexprNonCopyMoveConstructor`, `HasMutableFields`/`HasNoMutableFields`, `HasVariantMembers`/`HasNoVariantMembers`, and `AllowsConstDefaultInit`/`DoesNotAllowConstDefaultInit`.

Dependencies and integration role: depends on Clang AST dumping, JSON schema stability, `FileCheck`, and the test generator noted in the comment (`gen_ast_dump_json_test.py --filters=CXXRecordDecl`). It acts as a high-fidelity contract test for tooling or users that consume machine-readable AST dumps, especially around semantic record traits and implicit member synthesis.

Risks: highly brittle by design. It checks source offsets, line/column data, mangled names, implicit-node presence, and detailed `definitionData` subobjects; small frontend changes can require widespread updates. The test is also sensitive to target/ABI settings and to JSON formatting/order choices.

Study notes: this file is useful as a lookup table for how Clang maps concrete C++ constructs to JSON flags. It also shows that some traits are reflected indirectly through nested declarations, such as anonymous-union lowering into `FieldDecl` plus `IndirectFieldDecl`, or in-class initializers producing an `IntegerLiteral` child.
