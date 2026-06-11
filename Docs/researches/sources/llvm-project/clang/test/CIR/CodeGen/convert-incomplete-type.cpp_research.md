# Research: sources/llvm-project/clang/test/CIR/CodeGen/convert-incomplete-type.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/convert-incomplete-type.cpp`
- Purpose: tests calling through a function pointer returning a type that was incomplete at pointer declaration time but complete at call time.
- Important symbols/config: global `Delayed (*fp)();`, later-completed `struct Delayed { int x; };`, and call `Delayed result = fp();`.
- Dependencies: front-end type completion rules plus function-pointer call lowering.
- Integration role: confirms CIR can represent the completed return type in calls even when the earlier declaration used an incomplete type.
- Risks: explicit ABI mismatch remains: CIR-lowered LLVM returns `%struct.Delayed`, while OGCG uses an `i32` ABI form on this target.
- Study notes: useful for separating semantic type completeness from ABI lowering completeness.
