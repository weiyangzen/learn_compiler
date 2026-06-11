# Research: sources/llvm-project/clang/test/CodeGenCXX/pr40771-ctad-with-lambda-copy-capture.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pr40771-ctad-with-lambda-copy-capture.cpp`
Despite the filename, the visible test is about exception-safe global initialization of `T t{R{q}, S{q}}`. It checks temporary construction order, cleanup flags, landingpad paths, and destructor calls; risk is double-destruction or leaked temporaries in aggregate/base initialization with EH enabled.
