# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Clang.h

Source group: `group-004902-506fa827bdf3`
Grouped report: `Docs/researches/groups/group-004902-506fa827bdf3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Clang.h`
- Declares the main Clang driver-side tool interfaces used to turn `Compilation`/`JobAction` state into concrete compiler, assembler, offload, and linker-wrapper jobs.
- `tools::Clang` is the central compiler tool abstraction. Key responsibilities exposed here are preprocessing option assembly, target option rendering, per-architecture target arg injection (`AddAArch64TargetArgs`, `AddRISCVTargetArgs`, `AddX86TargetArgs`, etc.), Objective-C runtime handling, CL-mode arg translation, and final `ConstructJob`.
- `HasBackend` distinguishes whether this tool instance can invoke the integrated LLVM backend; the class also advertises integrated CPP/assembler/backend/IR emission capabilities via overrides.
- The header shows driver support for compilation database emission through mutable `CompilationDatabase` state plus `DumpCompilationDatabase*` helpers, implying `ConstructJob` can side-effect JSON-like build metadata while still being logically `const`.
- Other declared tools are integration points for offloading and binary packaging: `ClangAs`, `OffloadBundler`, `OffloadPackager`, and `LinkerWrapper`. They all fit the same `Tool` interface and are selected by toolchains/actions elsewhere.
- `getCXX20NamedModuleOutputPath` is a notable build-output policy helper. Its comment documents precedence between `-fmodule-output=`, explicit `-o -c`, and inferred input-based naming.
- Dependencies are driver-core types (`Tool`, `Compilation`, `JobAction`, `InputInfo`), LLVM option parsing, target triples, and `ObjCRuntime`.
- Risk/study note: this file is interface-only. Behavior is spread across corresponding `.cpp` implementations, so understanding real flag ordering and output naming requires following `ConstructJob` and the target-specific helpers there.
