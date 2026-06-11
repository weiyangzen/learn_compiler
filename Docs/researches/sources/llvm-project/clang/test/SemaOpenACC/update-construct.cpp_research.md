# Research: sources/llvm-project/clang/test/SemaOpenACC/update-construct.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/update-construct.cpp`
Purpose: semantic coverage for `update` ordering, required clauses, statement-placement bans, async/wait parsing, and varlist restrictions. Important symbols: `Var`, `SomeS`, template `varlist_restrictions_templ`; tests `self/host/device` presence, `device_type` ordering, `if_present`, `async`, `wait`, and ban on subarray-member expressions like `Array[0:1].MemberOfComp`. Dependencies: `-fopenacc -verify`. Integration role: locks both parser and Sema behavior for `update` as a standalone directive and its data-item grammar. Risks: placement diagnostics (`if`/`while`/`label` bodies) depend on statement classification logic shared with other directives. Study notes: two main rules are “must name a transfer direction” and “varlists allow sections, but not member selection off a sectioned class object”.
