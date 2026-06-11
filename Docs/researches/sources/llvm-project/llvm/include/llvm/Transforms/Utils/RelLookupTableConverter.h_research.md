# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/RelLookupTableConverter.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/RelLookupTableConverter.h`
Purpose: declares a module pass that rewrites absolute pointer lookup tables into relative tables plus `llvm.load.relative`-style access, improving PIC-friendliness. Important symbol: `RelLookupTableConverterPass::run(Module&, ModuleAnalysisManager&)`. The file comment is valuable: it documents the before/after IR pattern and resulting ABI-relevant layout change from pointer arrays to relative-offset arrays. Risk/study note: this affects global constant representation and codegen assumptions around switch/jump tables.
