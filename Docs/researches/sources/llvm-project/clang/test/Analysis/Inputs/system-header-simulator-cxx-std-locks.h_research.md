# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx-std-locks.h

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx-std-locks.h`
Purpose: minimal system-header simulator for `std::mutex` and `std::lock_guard`.  
Key symbols/deps: `#pragma clang system_header`, `std::mutex::lock/unlock`, `lock_guard(std::mutex&)`; used in lock-state and suppression tests.
