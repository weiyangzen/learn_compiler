# Research: sources/llvm-project/clang/test/InterfaceStubs/driver-test2.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/driver-test2.c`
Purpose: tests two-step workflow: per-object stub emission then merged IFS output. Important symbols: local `bar`, `main`, plus `data`, `strongFunc`, `weakFunc` from other objects. Integration: covers `-emit-interface-stubs -emit-merged-ifs` on object inputs. Risks/study: verifies merge phase, not frontend symbol discovery alone.
