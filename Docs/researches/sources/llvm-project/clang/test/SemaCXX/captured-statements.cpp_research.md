# Research: sources/llvm-project/clang/test/SemaCXX/captured-statements.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/captured-statements.cpp`
Purpose: tests `#pragma clang __debug captured` semantics and recovery. Important symbols: nested lambdas, `test_obj_capture`, `test_this_capture`, `template_capture_var`, `Val`, `captured_sum`. Dependencies/config: C++11 with `-fblocks`. Integration role: checks variable/object/`this` capture rules, mutability diagnostics inside non-mutable lambdas, template instantiation recovery, variadic recursion, and invalid attribute placement before captured statements. Risks/study notes: pragma-driven paths are niche and diagnostic wording is part of the value here.
