# Research: sources/llvm-project/clang/test/CodeGenCXX/global-init-darwin.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/global-init-darwin.cpp`
- Purpose: minimal Darwin-specific check that multiple global initializations land in the `__TEXT,__StaticInit` section.
- Important symbols/config: globals `A a; A as[2]; int i = B().f();`.
- Dependencies/integration: Darwin Mach-O section naming; focuses on section placement of synthetic init functions, not detailed IR shape.
- Risks/study notes: coarse but platform-specific; section naming changes would break startup behavior/tooling assumptions.
