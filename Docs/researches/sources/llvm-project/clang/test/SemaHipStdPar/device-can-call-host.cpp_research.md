# Research: sources/llvm-project/clang/test/SemaHipStdPar/device-can-call-host.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaHipStdPar/device-can-call-host.cpp`
HIPStdPar semantic test showing device-side code may call implicitly host/unannotated functions under `--hipstdpar`. It covers destructors, member functions, operators, conversions, templates, explicit destructor calls, and specialized member templates. This is toolchain-policy coverage for host/device annotation interpretation, not algorithm correctness.
