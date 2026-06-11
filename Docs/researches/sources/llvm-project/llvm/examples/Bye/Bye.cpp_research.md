# Research: sources/llvm-project/llvm/examples/Bye/Bye.cpp

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/Bye/Bye.cpp`
Purpose: sample LLVM pass plugin supporting both legacy and new pass managers, plus a pre-codegen callback. Important symbols: CLI opts `Wave`, `LastWords`; `runBye`, `LegacyBye`, `Bye`, `registerPassBuilderCallbacks`, `preCodeGenCallback`, `getByePluginInfo`, optional weak `llvmGetPassPluginInfo`. Dependencies: pass/plugin APIs, `PassBuilder`, `TargetMachine`, `CodeGenFileType`, `raw_pwrite_stream`. Integration role: minimal reference for registering a pipeline-parsed pass (`goodbye`), an extension-point callback, and a codegen interception hook. Risks: plugin intentionally relies on tool process already providing `Support`/`Core`; `LastWords` only supports assembly output and otherwise emits a context error. Study notes: this is a compact canonical example of the pass plugin ABI surface.
