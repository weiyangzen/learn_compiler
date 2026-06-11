# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-multi-parm-span.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-multi-parm-span.cpp`
Purpose: stress-tests grouping logic for parameter and local-variable fix-its when bounds information must propagate across assignments. It covers singleton parameters, multiple parameters that must all be fixed together, locals implying parameter fixes, parameters implying local fixes, cases blocked by one unfixable participant, and non-interference from lambda/block parameters. Integration role is higher-order fix-it coordination rather than local rewrites. Study note: the emitted wrapper overloads plus `[[clang::unsafe_buffer_usage]]` annotations are a core part of the parameter-fixit strategy.
