# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-captures.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-captures.cpp`

- Purpose: checks how Windows SEH filter/finally helper funclets capture locals, parameters, `this`, statics, and lambda captures.
- Important symbols/config: `test_freefunc`, `S::test_method`, `V::test_virtual`, lambda in `test_lambda`, and `[=]` lambda using `this`.
- Dependencies/integration: exercises `llvm.localescape`, `llvm.eh.recoverfp`, `llvm.localrecover`, and codegen of synthetic filter/finally helpers.
- Risks/study notes: the essential detail is frame-variable recovery, not exception semantics. Valuable when tracing how Clang reconstructs captured state in out-of-line SEH funclets.
