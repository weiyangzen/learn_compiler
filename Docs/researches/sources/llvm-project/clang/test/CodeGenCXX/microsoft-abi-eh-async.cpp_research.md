# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-async.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-async.cpp`
Assembly-level x64 MSVC EH test under `/EHa` with import-call optimization, focused on when the backend inserts NOPs after calls so IP-to-state tables and async EH regions stay correct. `HasDtor`, `might_throw`, `does_not_throw`, and several control-flow patterns exercise state transitions, destructor tail calls, join blocks, and tail calls; this is backend-sensitive and risky around codegen scheduling rather than C++ semantics.
