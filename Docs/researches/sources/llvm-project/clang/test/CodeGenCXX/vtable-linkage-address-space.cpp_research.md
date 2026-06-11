# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-linkage-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-linkage-address-space.cpp`
Purpose: verify vtable/typeinfo/VTT linkage classes for ordinary, anonymous-namespace, template, explicit-instantiation, and `extern template` cases on AMDGPU address-space targets, including `available_externally` under optimized no-pass IR. Important symbols are `A`-`I`, explicit specializations `E<char>`, `F<char>`, instantiations `E<short>`, `F<short>`, and `extern template` cases `E<int>`, `F<int>`, `I<int>`. Dependencies are Itanium linkage rules, COMDATs, VTT construction, and address-space vtable lowering. Risk/study note: this file ties together key-function logic and template-instantiation visibility; it is easy to regress one without noticing until link-time.
