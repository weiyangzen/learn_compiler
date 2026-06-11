# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh.cpp`

- Purpose: large Windows SEH/C++ EH interaction suite covering personality selection, nested `__try/__except/__finally`, inline/lambda SEH, funclet generation, and semantic restrictions on `__try` in functions requiring C++ unwinding.
- Important symbols/config: `use_cxx`, `use_seh`, `nested_finally`, `use_seh_in_lambda`, inline `use_seh_in_inline_func`, and diagnostic modes `ERR_*`/`NOERR*`.
- Dependencies/integration: tests choice of `__CxxFrameHandler3` vs `__C_specific_handler`, generated filter/finally helpers, `llvm.localaddress`, and front-end rejection of forbidden unwinding contexts.
- Risks/study notes: this file mixes IR-shape tests with semantic diagnostics. The main study axis is “pure SEH funclet lowering” versus “SEH inside a function that also needs C++ object cleanup”.
