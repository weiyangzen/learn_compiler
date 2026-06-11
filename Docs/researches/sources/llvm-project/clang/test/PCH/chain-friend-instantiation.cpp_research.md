# Research: sources/llvm-project/clang/test/PCH/chain-friend-instantiation.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-friend-instantiation.cpp`
Purpose: regression for friend template declarations and instantiation through chained PCH. Important symbols are `TClass`, `NS::TBaseClass`, friend function template `problematic`, alias `TStr`, and `crash` invoking `unconst<TStr>(p)`. Dependencies/integration: friend injection/lookup, template type aliases, and chained AST merge. Risk/study note: friend visibility bugs often surface only after multiple AST layers.
