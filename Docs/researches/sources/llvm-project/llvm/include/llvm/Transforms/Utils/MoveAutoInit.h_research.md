# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/MoveAutoInit.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/MoveAutoInit.h`
Purpose: declares a function pass that tries to move auto-init-marked instructions closer to use sites, usually under guards. Important symbol: `MoveAutoInitPass::run(Function&, FunctionAnalysisManager&)`. Integration role: profitability/overhead reduction for trivial auto-var init instrumentation. Study note: the header only states intent; exact profitability heuristics are hidden.
