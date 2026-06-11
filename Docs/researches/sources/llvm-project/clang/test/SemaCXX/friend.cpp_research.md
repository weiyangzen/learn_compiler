# Research: sources/llvm-project/clang/test/SemaCXX/friend.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend.cpp`
Purpose: very broad suite for friend declaration legality, scope restrictions, default arguments, ADL visibility, friend definitions, destructor friendship, using-declaration targets, typo correction, and lookup visibility over time. Symbols/config: namespaces `test0`-`test11`, `pr21851`, `tag_redecl`, `default_arg`, `PR33222`, `qualified_friend_no_match`, and many friend function/class forms. Dependencies/integration: core Sema regression file for friendship rules and resulting lookup behavior, with many expected notes tied to visibility and matching decisions. Risks/study: this is a dense reference for friend semantics; especially useful are `test10`’s ADL-only visibility cases and `test8`’s prohibition on befriending the target of a using declaration.
