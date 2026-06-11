# Research: sources/llvm-project/clang/test/Modules/cxx20-hu-03.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-hu-03.cpp`
Purpose: verifies `#pragma once` works when processing headers as C++20 header units, including a header unit importing another header unit. Role: include-once semantics regression. Risk: relies on correct duplicate suppression across direct and indirect imports.
