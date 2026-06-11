# Research: sources/llvm-project/clang/test/CodeGen/mangle-windows-rtd.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-windows-rtd.c`
Purpose: checks that `-mrtd` changes default calling convention/name decoration on i386 MinGW. `f1` should become stdcall-decorated even without an explicit attribute, while explicitly attributed `__stdcall f2` and `__fastcall f3` retain their expected decorated names and IR calling conventions. Integration role: this is a frontend ABI-flag regression test. Study note: it isolates `-mrtd` from the broader Windows mangling matrix covered elsewhere.
