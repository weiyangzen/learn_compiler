# Research: sources/llvm-project/clang/test/CodeGen/fp-reassoc-pragma.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-reassoc-pragma.cpp`
Purpose: regression coverage for `#pragma clang fp reassociate(on|off)` scope, file-level persistence, and template interaction. Symbols include `fp_reassoc_simple`, `fp_reassoc_scoped`, `template_reassoc`, `fp_file_scope_on/stop`, `fp_reassoc_many`, and `helper_func`; checks look for `reassoc`-flagged `fadd/fmul/fdiv` only where expected. Dependencies are C++ pragma parsing, LLVM fast-math flag emission, and file-scope pragma state. Risks/study notes: called functions do not inherit caller pragmas, so `fp_reassoc_call_helper` is the important non-propagation sentinel.
