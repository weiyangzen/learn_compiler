# Research: sources/llvm-project/clang/test/Index/skip-parsed-bodies/pragma_once.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/pragma_once.h`
Purpose: additional header for skip-body indexing with `#pragma once`. It declares `some_val` and template `TS<T>::tsmeth()` whose body touches `some_val` and undefined `undef_tsval`; `compile_commands.json` checks whether the method body is indexed or skipped and whether its reference/diagnostic survives. Study note: useful specifically for `#pragma once` include tracking plus templated method-body skipping.
