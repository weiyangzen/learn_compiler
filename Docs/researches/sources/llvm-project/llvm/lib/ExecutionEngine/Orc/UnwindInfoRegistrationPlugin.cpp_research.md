# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/UnwindInfoRegistrationPlugin.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/UnwindInfoRegistrationPlugin.cpp`
Purpose: JITLink plugin that collects Mach-O unwind metadata/code ranges and installs allocation actions to register/deregister them in the executor. Important pieces are `Create`, `modifyPassConfig`, and `addUnwindInfoRegistrationActions`; it scans `__eh_frame` and `__unwind_info`, builds merged executable `CodeRanges`, resolves a `DSOBaseName` symbol, and emits wrapper calls for register/deregister actions. Dependencies include `jitlink::LinkGraph`, Mach-O section-name constants, ORC shared bridge signatures, and allocation actions. Risks/study notes: this is Mach-O specific, depends on `KeepAlive` edges to discover code referenced by unwind info, and fails if the DSO base symbol is absent.
