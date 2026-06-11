# Research: sources/llvm-project/clang/test/Modules/Inputs/PR27513/mystring.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/mystring.h`
Guarded `basic_string` stub with nested `_Alloc_hider`, destructor creating local hider, and `extern template class basic_string<char>;`. Role is repeated class-template/extern-template merge fixture. Risk/study: destructor body forces definition emission.
