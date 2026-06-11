# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-function-calls.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-calls.cpp`
Purpose: baseline virtual call lowering, including virtual bases and `[[noreturn]]` virtuals under `-fstrict-vtable-pointers`. `PR5021` covers ordinary and virtual-base calls; `VirtualNoreturn::f` checks that a virtual call to a noreturn function is still emitted as a call without immediately marking following IR unreachable, while optimized mode adds invariant-load metadata. Risk is over-propagating noreturn or mishandling vtable invariants.
