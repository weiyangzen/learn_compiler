# Research: sources/llvm-project/clang/test/PCH/cxx-templates.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-templates.h`
Purpose: massive template fixture for the prior file. Important symbols include primary/partial/explicit class templates, member templates, friends, extern templates, nested expansions, variable templates inside class scope, specialization-location cases, and cyclic template dependencies. Dependencies/integration: template parsing, specialization tracking, constexpr/static data, and lazy instantiation. Risk/study note: many sections are reduced bug repros; comments identify the bug class.
