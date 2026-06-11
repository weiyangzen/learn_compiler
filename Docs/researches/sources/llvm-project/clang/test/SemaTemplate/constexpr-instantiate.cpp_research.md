# Research: sources/llvm-project/clang/test/SemaTemplate/constexpr-instantiate.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/constexpr-instantiate.cpp`
Purpose: checks when constexpr function / variable template instantiation is required, especially around use-before-definition, constant-expression contexts, and unevaluated contexts.

- Configuration: run twice under C++11, once with `-fexperimental-new-constant-interpreter`; expected diagnostics must match both evaluators.
- Important symbols: namespaces `UseBeforeDefinition`, `Unevaluated`, `Variables`, helpers like `consume`, `S<T>::k`, and many PR-specific minimized repros.
- Dependencies: semantic constant-evaluation machinery and template instantiation timing; no runtime/library behavior.
- Integration role: validates Clang’s rule for “instantiate only when constant evaluation could matter”, including braced-init-list narrowing checks and defaulted special member constexpr checks.
- Risks: comments explicitly note behavior following proposed-but-not-final standard direction; implementation may intentionally go beyond strict standard wording.
- Study notes: the key distinction is “syntactically referenced” versus “needed for constant evaluation”. The `Variables` section is especially useful for understanding when constexpr/static const variables trigger template instantiation.
