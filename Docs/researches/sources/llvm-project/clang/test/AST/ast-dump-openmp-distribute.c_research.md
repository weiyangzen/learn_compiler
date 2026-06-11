# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_reference.cpp`
Purpose: AST-dump regression for `#pragma omp begin/end declare variant` when variant/base matching depends on reference qualifiers, overload sets, and template-generated `move` calls. Important symbols are the local `remove_reference`/`move` utilities, `also_before`/`also_after` overload families, and `OMPDeclareVariantAttr` checks that distinguish implicit variant decls from inherited attrs on later matching definitions. Integration role: exercises Clang’s OpenMP variant resolution plus AST `PseudoObjectExpr` modeling of base-call plus selected variant-call. Risks/study notes: very brittle to AST printer naming, overload ranking, and value-category handling; the tests specifically prove some overloads must not match (`float&` vs `float&&`) while others do (`double&`, `short&&`).

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_1.cpp`
Purpose: verifies declare-variant behavior through templates and non-type template parameters in both C and C++ parsing modes. Key pieces are `test1<T>()`, which leaves `also_after` unresolved until instantiation, and `test2<also_before>()`, which checks that a function-pointer template argument still routes through the selected variant via `PseudoObjectExpr`. Dependencies/integration: relies on `-fopenmp`, AST dumping, and FileCheck validation of `OMPDeclareVariantAttr` on base decls and instantiated calls. Risks/study notes: sensitive to two-phase lookup and instantiation details, especially how Clang preserves both base and variant callees in the AST.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_2.cpp`
Purpose: covers the OpenMP `extension(allow_templates)` path, where declare-variant is allowed to bind template and non-template entities that otherwise would not match standard rules. Important symbols are the template families `also_before`, `also_after`, mismatch cases (`also_after_mismatch`, `also_before_mismatch`), and `only_def`, which exists only inside the variant region and checks that variant-only template definitions still materialize in the AST. Integration role: validates that Clang attaches `OMPDeclareVariantAttr` to both primary templates and concrete instantiations. Risks/study notes: the mismatch cases are the point; they show Clang still builds variant templates even when they are not selected for the ordinary base function.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_3.cpp`
Purpose: regression for PR47655 around template variants with dependent constructions that would be ill-formed only if instantiated. Key symbols are template `S<T>`, the specialized variant overloads taking `S<T>`, and the `special` function proving an actually-instantiated dependent variant path works. Dependencies/integration: the RUN lines split C++11/14 and C++17+ because move-construction and temporary materialization differ in the AST, especially for `S<int>(0, 0)` in `test()`. Risks/study notes: protects against premature semantic checking of never-instantiated variant bodies and against AST drift across language modes.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_4.cpp`
Purpose: checks template-parameter-count mismatch behavior under `extension(allow_templates)`. Important symbols are `template_number_mismatch_1` and `_2`: the first demonstrates a variant template with a different arity should not replace the base two-parameter template instantiation, while the second shows direct use of the one-parameter template variant path. Integration role: validates Clang’s template matching rules before variant substitution and confirms `PseudoObjectExpr` is emitted only where a variant is actually selected. Risks/study notes: small source, but it is guarding a subtle ABI-relevant matching rule for templated symbol selection.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-cancel.c`
Purpose: AST shape test for `#pragma omp cancel parallel` inside a `parallel` region. Important nodes are `OMPParallelDirective`, nested `CapturedStmt`/`CapturedDecl`, and `OMPCancelDirective` marked `openmp_standalone_directive`; the check also asserts the generated implicit TID/context parameters. Integration role: ensures Clang lowers cancel into the OpenMP AST with the expected captured-region plumbing. Risks/study notes: intentionally minimal and fragile to captured-parameter naming or standalone-directive classification changes.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-cancellation-point.c`
Purpose: same structural coverage as the cancel test, but for `#pragma omp cancellation point parallel`. Key symbols are `OMPCancellationPointDirective` plus the same enclosing `OMPParallelDirective` capture machinery. Integration role: distinguishes cancellation-point AST emission from full cancel while reusing the same OpenMP region lowering path. Risks/study notes: mainly guards directive kind spelling and capture layout.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-critical.c`
Purpose: confirms `#pragma omp critical` dumps as an `OMPCriticalDirective` wrapping the following statement. Important configuration is the `-implicit-check-not=openmp_structured_block` FileCheck guard, which makes sure no extra structured-block artifact appears. Integration role: a minimal sanity test for one of the simplest structured OpenMP directives. Risks/study notes: low semantic coverage; mostly a printer/regression lock.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-declare-variant-extensions-messages.c`
Purpose: diagnostic test for invalid or duplicated OpenMP match extensions within `omp declare variant`. Important cases are `match_any` with `match_all` in the same selector, repeated `match_none`, and mixing `vendor(...)` with multiple extension properties; expected comments pin exact error/warning/note text. Integration role: exercises semantic validation rather than AST dumping, in both C and C++ modes. Risks/study notes: highly message-fragile; useful for understanding selector-property uniqueness rules.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-declare-variant-extensions.c`
Purpose: broad coverage of OpenMP selector extensions `match_any`, `match_none`, and `match_all`, including single-function `declare variant` and `begin/end declare variant` forms. Important symbols are the `picked*`/`not_picked*` functions, `base1`-`base13`, and `overloaded1`/`overloaded2`; the AST checks verify `OMPDeclareVariantAttr` payloads and `PseudoObjectExpr` call rewriting only for the selected variants. Integration role: this is the main end-to-end selection matrix for extension-based variant matching. Risks/study notes: includes an intentionally unparsable block (`NOT PARSED`) to keep selection boundaries honest; very sensitive to frontend matching policy and AST call-lowering details.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for-simd.c`
Purpose: AST regression for combined `distribute parallel for simd` loops with varying nesting and `collapse`. Important nodes are `OMPDistributeParallelForSimdDirective`, `OMPCollapseClause`, nested `ForStmt`s, and the extra implicit params `.global_tid.`, `.bound_tid.`, `.previous.lb.`, `.previous.ub.`, and `__context` that show combined-dispatch lowering. Integration role: documents how Clang captures enclosing loop bounds from parameters and duplicates loop vars inside the captured region. Risks/study notes: useful comparison point against the non-`simd`, non-`parallel`, and plain `for simd` tests; the exact implicit parameter set is the main moving target.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for.c`
Purpose: same matrix as above for `distribute parallel for` without SIMD. Important symbols are `OMPDistributeParallelForDirective` and the same capture/loop-shape checks across one, two, and three nested loops with collapse clauses. Integration role: isolates the AST produced by the `distribute+parallel for` combination so it can be compared against the `simd` and plain `distribute` forms. Risks/study notes: exact source locations on the final `DeclRefExpr`s differ slightly from sibling tests, which makes FileCheck updates easy to get wrong.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-simd.c`
Purpose: validates the AST for `distribute simd` directives. Key node difference versus the combined parallel forms is `OMPDistributeSimdDirective` and the smaller implicit-capture surface: only `__context` is checked, not OpenMP runtime TID/bounds temporaries. Integration role: separates pure distribute+SIMD lowering from distribute+parallel scheduling. Risks/study notes: a good study file for seeing which implicit params come from parallel execution versus loop distribution itself.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-flush.c`
Purpose: minimal AST test for standalone `#pragma omp flush`. Important symbol is `OMPFlushDirective` marked `openmp_standalone_directive`, with no captured region or child statements. Integration role: locks down AST emission for a directive that affects memory semantics but has almost no syntax tree structure. Risks/study notes: tiny but valuable for preventing accidental wrapping in structured-block machinery.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-for-simd.c`
Purpose: exercises `for simd` AST generation across nested loops and `collapse`. Important nodes are `OMPForSimdDirective`, optional `OMPCollapseClause`, `CapturedStmt`, and the single implicit `__context` parameter. Integration role: baseline for OpenMP worksharing+SIMD without outer `parallel` or `distribute`. Risks/study notes: compare against `for.c` and `distribute-simd.c` to see which AST differences come from worksharing versus distribution.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-for.c`
Purpose: baseline AST test for `#pragma omp for` with one to three nested loops and collapse levels. Key symbols are `OMPForDirective`, `OMPCollapseClause`, `CapturedStmt`, and captured parameter references tagged `refers_to_enclosing_variable_or_capture`. Integration role: acts as the simplest worksharing-loop reference point used implicitly by the richer combined-directive tests. Risks/study notes: like the other loop tests, it is mostly structural; semantic scheduling clauses are not covered here.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-master.c`
Purpose: confirms `#pragma omp master` is represented as `OMPMasterDirective` containing the following statement. Important configuration is again the negative check against synthetic `openmp_structured_block` output. Integration role: minimal coverage for a classic single-thread execution directive. Risks/study notes: low behavior coverage; mostly useful as a directive-kind smoke test.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-ordered.c`
Purpose: covers both plain `ordered` regions and ordered clauses on `omp for`, including `depend(source)` in the OpenMP 5 ordered-depend form. Important symbols are `OMPOrderedDirective`, `OMPOrderedClause` with and without an integer argument, and `OMPDependClause` attached to the standalone ordered directive inside the loop body. Integration role: verifies that Clang distinguishes a captured ordered block from ordered metadata on a worksharing loop. Risks/study notes: the `depend(source)` case is the most semantically interesting one and likely the first to break if ordered-depend AST modeling changes.
