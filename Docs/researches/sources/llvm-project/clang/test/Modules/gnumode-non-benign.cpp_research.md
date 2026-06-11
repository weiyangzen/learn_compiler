# Research: sources/llvm-project/clang/test/Modules/gnumode-non-benign.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/gnumode-non-benign.cpp`
Purpose: ensures submodules are built with the same GNU mode setting as the main compile (`-std=c++11` here, so `GNUMode=0`). Dependency: `module.h` from inputs. Role: language-option propagation regression. Risk: underlying module input is intentionally incompatible with GNU mode.
