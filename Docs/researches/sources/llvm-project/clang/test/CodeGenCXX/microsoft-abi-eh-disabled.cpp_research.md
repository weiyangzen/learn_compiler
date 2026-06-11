# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-disabled.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-disabled.cpp`
Backend assembly test similar to the async/ip2state files but with exceptions disabled (`-EHs-c-`), ensuring no IP2State tables are emitted while ordinary call/NOP/epilogue placement remains sensible. The same `HasDtor`-based control-flow patterns are reused; study note: useful contrast with enabled-EH files to isolate backend padding caused by EH metadata versus plain prologue/epilogue rules.
