# Research: sources/llvm-project/clang/test/CodeGenCXX/call-conv-thru-alias.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/call-conv-thru-alias.cpp`
- Purpose: verifies destructor aliases preserve Windows `thiscall` ABI and static-destruction registration.
- Key pieces: `Base` / `Derived` virtual destructors, `Derived::inst`, alias expectations for `"??1Derived@@UAE@XZ"`, and generated init/fini helpers.
- Integration / risks / study notes: important for alias-based constructor/destructor emission on i686 Windows; failure mode is ABI breakage via wrong calling convention on aliased destructors.
