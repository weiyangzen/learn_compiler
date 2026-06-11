# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-terminate.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-terminate.cpp`
Tests noexcept termination lowering on Windows x64, distinguishing MSVC 2013 (`terminate`) from 2015+ (`__std_terminate`) in a cleanup funclet after an `invoke` to `may_throw()`. This is a compact but important policy test for runtime entry point selection and funclet-attached termination calls.
