# Research: sources/llvm-project/clang/unittests/Tooling/CRTPTestVisitor.h

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/CRTPTestVisitor.h`
- Purpose: provides CRTP-based test visitors layered on top of `RecursiveASTVisitor` and the non-CRTP utilities from `TestVisitor.h`.
- Important symbols: `CRTPTestVisitor<T>`, `CRTPExpectedLocationVisitor<T>`, `shouldVisitTemplateInstantiations`, `shouldVisitImplicitCode`, `InvokeTraverseDecl`.
- Dependencies/integration: bridges `RecursiveASTVisitor<T>` with `detail::TestVisitorHelper` / `ExpectedLocationVisitorHelper`; lets tooling tests opt into full traversal including implicit nodes and template instantiations.
- Integration role: reusable header for visitor-style unit tests where compile-time dispatch is preferred over virtual overrides.
- Risks/study notes: always returning `true` for implicit/template-instantiation visitation increases traversal surface; tests using this helper implicitly commit to that behavior.
