# Research: sources/llvm-project/clang/test/CodeGenCXX/auto-var-init-attr.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/auto-var-init-attr.cpp`
- Purpose: checks how `__declspec(no_init_all)` disables `-ftrivial-auto-var-init=zero` at function and type scope.
- Important symbols/config: `test_no_attr` should zero-initialize locals; `test_attr_on_function` should skip all auto-init due to function attribute; `test_attr_on_decl` should skip for variables whose types carry `no_init_all`.
- Dependencies/integration: MS-style declspec attributes interacting with Clang’s trivial auto-init pass.
- Risks: only zero mode is tested here, not pattern mode. Good study note: disabling can be applied at the enclosing function or per-type declaration.
