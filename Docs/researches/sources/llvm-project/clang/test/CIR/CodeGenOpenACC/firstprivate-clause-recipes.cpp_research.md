# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/firstprivate-clause-recipes.cpp

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/firstprivate-clause-recipes.cpp`
- Purpose: spot-checks generated `acc.firstprivate.recipe` IR for complex C++ aggregates, especially multi-dimensional arrays and pointer-shaped data with runtime bounds.
- Important symbols/configuration: recipe symbols include `init`, `copy`, and `destroy` regions; the file checks nested `acc.get_lowerbound`/`get_upperbound`, `cir.ptr_stride`, dynamic `cir.alloca`, `cir.copy`, and reverse-order destructor calls for `CtorDtor`.
- Dependencies/integration: this sits at the intersection of OpenACC clause lowering, CIR aggregate layout/stride math, and C++ lifetime rules; the comment notes broader coverage comes from `private` tests, so this file focuses on recipe-specific edge cases.
- Risks/study notes: extremely brittle to recipe naming, pointer topology construction, and loop direction; the key study point is how CIR builds private storage for sliced pointer trees and destroys elementwise objects in reverse bound order.
