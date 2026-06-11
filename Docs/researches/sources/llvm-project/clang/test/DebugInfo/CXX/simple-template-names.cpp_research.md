# Research: sources/llvm-project/clang/test/DebugInfo/CXX/simple-template-names.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/simple-template-names.cpp`
Large policy test for `-gsimple-template-names` modes (`mangled`, `simple`, default/full`) across ordinary templates, function types, lambdas, unnamed entities, non-type parameters, `_BitInt`, conversion operators, and template-template parameters. It integrates pretty-name reconstruction with debug flags like `DIFlagNameIsSimplified`; the main risk is generating non-reconstructible or ambiguous names without correctly falling back to full spellings.
