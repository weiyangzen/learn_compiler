# Research: sources/llvm-project/bolt/include/bolt/Rewrite/MachORewriteInstance.h

## Purpose

`MachORewriteInstance.h` declares the Mach-O counterpart to BOLT's rewrite driver. It coordinates reading a Mach-O object, building functions and CFGs, applying optimization passes, linking emitted code, writing instrumentation sections, and producing a rewritten file.

## Important APIs and Data Structures

- `MachORewriteInstance` owns the input `MachOObjectFile`, tool path, `BinaryContext`, `NameResolver`, `BOLTLinker`, and output file.
- Pipeline helpers include `readSpecialSections()`, `discoverFileObjects()`, `adjustCommandLineOptions()`, `processProfileData()`, `disassembleFunctions()`, `buildFunctionsCFG()`, `postProcessFunctions()`, `runOptimizationPasses()`, `emitAndLink()`, `writeInstrumentationSection()`, and `rewriteFile()`.
- `create()` wraps construction in `Expected<std::unique_ptr<MachORewriteInstance>>`.
- `setProfile()` installs profile data; `run()` executes the full pipeline.

## Control Flow

Construction initializes the Mach-O rewrite context and reports failures through an `Error` parameter or `create()`. `run()` proceeds through discovery, special-section reading, option adjustment, profile processing, disassembly, CFG construction, postprocessing, optimization, emission/linking, instrumentation writing, and final file rewrite.

## Dependencies

The header depends on `BOLTLinker`, `NameResolver`, LLVM `Error`, `ToolOutputFile`, `raw_pwrite_stream`, Mach-O object support, `BinaryContext`, and `ProfileReaderBase`.

## Integration Points

This class is the top-level Mach-O driver for BOLT-like workflows. It shares core abstractions with the ELF `RewriteInstance`: `BinaryContext`, profile readers, pass manager, linker, and runtime instrumentation support.

## Risks

The constructor can fail, so callers should prefer `create()` or check the error parameter. Mach-O support must keep section, symbol, and instrumentation handling aligned with platform-specific object semantics rather than assuming ELF behavior. Pipeline stages depend on earlier state being complete.

## Test and Build Signals

Build signals include compiling Mach-O rewrite support with LLVM object APIs. Behavioral signals include successful `create()`, profile loading, function discovery, CFG construction, optimization, emission/linking, instrumentation-section writing, and valid rewritten Mach-O binaries.
