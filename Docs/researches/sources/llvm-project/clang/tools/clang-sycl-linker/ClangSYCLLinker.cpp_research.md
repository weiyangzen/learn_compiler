# Research: sources/llvm-project/clang/tools/clang-sycl-linker/ClangSYCLLinker.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/clang-sycl-linker/ClangSYCLLinker.cpp`
Purpose: standalone SYCL device-link pipeline driver. It parses linker-specific options, collects LLVM bitcode inputs, links them with optional SYCL device libraries, optionally splits the linked module into multiple device images, runs LLVM backend codegen, optionally invokes Intel AOT tools, then packs outputs into an `OffloadBinary`.

Important symbols/configuration: global flags `DryRun`, `Verbose`, `OutputFile`, `TempFiles`; option table generated from `SYCLLinkOpts.inc`; core stages `getInput`, `getSYCLDeviceLibs`, `linkDeviceCode`, `splitDeviceCode`, `runCodeGen`, `runAOTCompile`, `runSYCLLink`. Split behavior is controlled by `IRSplitMode`, `EntryPointCategorizer`, and `sycl-module-id` handling; only kernel entry points are currently emitted.

Dependencies/integration: heavy LLVM/Clang integration across IR parsing/linking (`Linker`, `parseIRFile`, `WriteBitcodeToFile`), target backend setup (`TargetRegistry`, `TargetMachine`), offload packaging (`llvm::object::OffloadBinary`), and external Intel tools (`ocloc`, `opencl-aot`). `main` wires option parsing, temp cleanup, and target initialization.

Risks/study notes: input handling currently accepts only LLVM bitcode despite comments about future SPIR-V support; `runCodeGen` emits object code but output filenames default to `.spv`, so naming and actual format should be traced carefully in surrounding build flow. `SPIRVDumpDir` is parsed but unused in this file. Triple resolution is strict and will hard-fail on mismatched input triples.
