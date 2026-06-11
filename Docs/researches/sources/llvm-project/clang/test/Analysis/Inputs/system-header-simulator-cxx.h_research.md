# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx.h`
Large C++ system-header fixture for analyzer tests. It declares a minimal `std` surface: iterator tags/traits, `vector`/`list`/`deque`/`forward_list`, `basic_string`, type traits, `copy`/`copy_backward`, `advance`/`next`/`prev`, smart pointers, streams, allocation APIs, `variant`, `set`/`unordered_set`, `atomic`, and global `new`/`delete`, all under `#pragma clang system_header`. Integration role is to give tests stable ABI/signature shapes and system-header semantics without pulling libc++; risk is that many definitions are intentionally partial or nonstandard, so it should be read as analyzer stimulus, not a correct STL model.
