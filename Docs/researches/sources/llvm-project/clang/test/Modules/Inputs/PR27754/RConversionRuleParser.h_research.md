# Research: sources/llvm-project/clang/test/Modules/Inputs/PR27754/RConversionRuleParser.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR27754/RConversionRuleParser.h`
Includes `algobase.h`, typedefs `true_type`, constructs it in `_Rb_tree` ctor, then includes `TSchemaType.h`. Role is typedef/template base merge regression. Risk/study: dependent typedef must remain visible across includes.
