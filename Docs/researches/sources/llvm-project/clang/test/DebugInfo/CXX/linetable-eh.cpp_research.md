# Research: sources/llvm-project/clang/test/DebugInfo/CXX/linetable-eh.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-eh.cpp`
Ensures introducing a landing pad does not perturb line-table entries for nearby real code, using `Foo::bar` with a `shared_ptr<Context>` temporary and EH-enabled codegen. The important metadata are the `dbg_declare` sites for `current_address`/`found_it` and the separate `landingpad` cleanup location; this catches line drift between normal code and compiler-synthesized EH paths.
