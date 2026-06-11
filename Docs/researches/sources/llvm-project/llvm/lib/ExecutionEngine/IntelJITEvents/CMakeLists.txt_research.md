# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/CMakeLists.txt

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/CMakeLists.txt`
- Purpose: build definition for the optional `LLVMIntelJITEvents` component.
- Important configuration: includes parent ExecutionEngine headers and external ITT API headers, builds `IntelJITEventListener.cpp`, links against `CodeGen`, `Core`, `DebugInfoDWARF`, `Support`, `Object`, `ExecutionEngine`, and `IntelJITProfiling`.
- Integration role: wires the VTune listener layer on top of the profiling shim library.
- Risks: assumes `ITTAPI_SOURCE_DIR` is populated and that external headers exist there; build success depends on the profiling subcomponent and external source checkout.
