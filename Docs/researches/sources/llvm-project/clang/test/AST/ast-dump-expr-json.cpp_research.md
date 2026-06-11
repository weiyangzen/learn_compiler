# Research: sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp/chunk-67234eeee9a6-00001-of-00002_research.md` |
| 2 | 262144-335154 | `Docs/researches/chunks/sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp/chunk-67234eeee9a6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-67234eeee9a6-00001-of-00002`

## `sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp`

Purpose: Clang frontend regression test for JSON AST dumping of C++ expression forms. The `RUN` line drives `%clang_cc1` with `-fcxx-exceptions`, `-std=gnu++17`, `-ast-dump=json`, and `-ast-dump-filter Test`, then checks the emitted JSON with `FileCheck`. This chunk is the first half of the file and mainly covers expression-node shape/metadata rather than semantic runtime behavior.

Important symbols/configuration:
- Minimal library scaffolding is declared inline so the test is self-contained: `std::size_t`, `std::type_info`, `std::bad_typeid`, and placement `operator new(std::size_t, void *)`.
- Test fixtures:
  - `struct S` with virtual destructor, `func(int)`, templated `foo<Ty>()`, and data member `i`.
  - `struct T : S` to exercise base/derived casts.
  - `template <typename> struct U {}` for dependent destructor/member syntax.
- Expression coverage functions:
  - `TestThrow()` checks `CXXThrowExpr` with and without operand.
  - `TestPointerToMember(...)` checks `.*`, `->*`, and calls through pointer-to-member functions.
  - `TestCasting(...)` checks `CXXConstCastExpr`, `CXXStaticCastExpr`, `CXXDynamicCastExpr`, `CXXReinterpretCastExpr`, including `castKind` and inheritance `path`.
  - `TestUnaryExpressions<Ts...>(int *p)` checks `sizeof...(Ts)`, `noexcept`, scalar/array/placement `new`, and scalar/array `delete`.
  - `TestPostfixExpressions(...)` checks direct/arrow member calls, template member calls, explicit destructor syntax, dependent destructor lookup, and `typeid(expr/type)`.
  - `TestPrimaryExpressions<Ts...>(Ts... a)` checks `this`, lambda captures (`this`, `*this`, pack captures, defaults, init-captures), lambda specifiers (`constexpr`, `mutable`, `noexcept`, trailing return), and fold expressions. The visible `CHECK` content heavily inspects lambda closure layout and generated methods like `operator()`, conversion operators, and `__invoke`.
  - ADL/non-ADL setup via `namespace NS`, `f`, `y`, and `TestADLCall` / `TestNonADLCall*` is present in source, but their `CHECK` coverage is not yet visible in this chunk.

Dependencies and integration role:
- Depends on LLVM’s test harness substitutions (`%clang_cc1`, `FileCheck`) and Clang JSON AST dumper stability.
- Lives under `clang/test/AST`, so its role is golden-output regression protection for AST schema/content. It validates not just node kinds but location/range fields, type strings, value categories, operator names, capture lowering, implicit fields, and referenced declarations.

Risks:
- Very brittle by design: checks hardcode source offsets, line/column data, mangled names, implicit nodes, and exact JSON structure. Legitimate frontend or dumper refactors can require large test updates.
- Inline fake standard-library declarations mean changes in Clang’s builtin operator resolution or ABI-facing defaults can shift expected `operator new/delete` bindings.
- Lambda checks are especially sensitive because they assert closure fields and synthesized members, which often change when Clang alters lowering details.

Study notes:
- Read this as a catalog of “what JSON AST guarantees today” for each expression family.
- The hand-written C++ above each block is usually less important than the `CHECK` assertions below it; those assertions reveal the exact AST contract being tested.
- For AST-dumper work, pay attention to recurring JSON fields here: `kind`, `type.qualType`, `valueCategory`, `castKind`, `opcode`, `operatorNewDecl`, `operatorDeleteDecl`, `typeArg`, `adjustedTypeArg`, `referencedDecl`, and lambda-generated `FieldDecl` / conversion members.
- This chunk ends mid-`TestPrimaryExpressions` verification, so conclusions should be limited to the visible expression families and partial lambda coverage.

### Chunk 2: `chunk-67234eeee9a6-00002-of-00002`

## `sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp`

This chunk is a Clang AST JSON dump regression test, expressed as `// CHECK` / `// CHECK-NEXT` expectations for FileCheck. It verifies the exact JSON structure emitted for selected C++ expressions and declarations, especially lambda expressions, fold expressions, ADL calls, non-ADL calls, using declarations, implicit casts, constructor expressions, and referenced declarations.

Important visible test targets include lambda AST output around lines 117-121, then function dumps for `TestADLCall`, `TestNonADLCall`, `TestNonADLCall2`, and `test_adl_call_three::TestNonADLCall3`. The lambda checks assert `LambdaExpr`, implicit lambda `CXXRecordDecl`, generated `operator()`, implicit conversion operators such as `operator int (*)()`, static `__invoke`, `definitionData`, explicit parameters, return statements, integer literals, and dependent `CXXFoldExpr` children. The ADL tests assert whether a `CallExpr` includes `"adl": true` and how the callee is represented via `ImplicitCastExpr` with `FunctionToPointerDecay` and nested `DeclRefExpr`.

The main dependency is LLVM’s lit/FileCheck test infrastructure and Clang’s AST JSON dumper behavior. The checked JSON includes source offsets, line/column positions, token lengths, mangled names, type spellings, value categories, constructor metadata, and referenced declaration summaries. Dynamic object IDs are intentionally matched with `0x{{.*}}`; file paths are matched with `{{.*}}`.

Integration role: this test protects Clang’s JSON AST dump schema and formatting for downstream consumers that rely on stable node kinds and fields. It also guards semantic details in AST serialization: ADL marking, found-vs-referenced declarations for `UsingShadowDecl`, constructor candidate metadata, implicit lambda members, and fold-expression child placement.

Risks: the test is highly brittle by design. Small parser, AST dumper, source layout, or formatting changes can alter offsets, token lengths, field ordering, implicit node emission, or type spelling and require updates. Because `CHECK-NEXT` is used heavily, any additional JSON field or reordered field can fail the test even if semantics remain valid. The chunk is partial, so surrounding source declarations for `NS::X`, `f`, `y`, templates, and the lit run lines are not visible here.

Study notes: read these checks as an executable AST schema specification. Pay attention to where Clang emits empty `{}` placeholders in `CXXFoldExpr` children, when `"adl": true` appears, and how qualified lookup via `using NS::f` records both `referencedDecl` and `foundReferencedDecl`. The lambda sections are useful examples of how closure classes and implicit call/conversion helpers are surfaced in JSON.
