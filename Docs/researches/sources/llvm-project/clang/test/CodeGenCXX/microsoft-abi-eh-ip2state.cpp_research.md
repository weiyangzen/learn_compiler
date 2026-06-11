# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-ip2state.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-ip2state.cpp`
Assembly-level x64 EH/IP2State test under `/EHsc`, checking NOP padding after calls that delimit EH state changes, including dllimport calls with import-call optimization and try/catch-generated state tables. It combines ordinary throwing/non-throwing calls, destructors, tail calls, and a catch case; main integration role is backend correctness for `.seh_*` regions and `$ip2state$` table boundaries.
