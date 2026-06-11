# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-thunks.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-thunks.cpp`
Exercises thunk generation when virtual overrides need `this` adjustment and also carry by-value or sret aggregate parameters/returns, in both 32-bit and 64-bit Microsoft ABIs. The three namespaces (`byval_thunk`, `stdcall_thunk`, `sret_thunk`) show musttail forwarding on x86 and ordinary adjusted forwarding on x64; study focus is the interaction between thunk shape, adjusted `this`, and ABI-specific aggregate passing.
