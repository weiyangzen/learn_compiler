# Research: sources/llvm-project/clang/test/SemaTemplate/default-arguments.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments.cpp`
Purpose: broad default template argument semantics suite, covering class/function templates, nested default arguments, template-template defaults, friend declarations, and context-sensitive substitution.

- Configuration: verified in default, C++98, and C++11 modes.
- Important symbols: `X`, `Z`, `p`, `X2::Inner1/NonType1/Inner3`, `X3`..`X7`, `DR1635::X`, `PR26134`, `friends::ns`, `GH68490`.
- Dependencies: default template argument parsing/substitution across type, non-type, and template-template parameters.
- Integration role: validates both immediate syntax rules and deferred substitution into defaults within nested templates and dependent contexts.
- Risks: many cases intentionally instantiate invalid defaults only when referenced; eager instantiation would over-diagnose.
- Study notes: `X2` is the core nested-substitution example; `PR26134` checks defaults are substituted in the current context, not the original declaration context.
