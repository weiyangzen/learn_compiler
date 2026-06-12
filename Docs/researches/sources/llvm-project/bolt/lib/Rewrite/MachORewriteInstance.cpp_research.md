# Research: sources/llvm-project/bolt/lib/Rewrite/MachORewriteInstance.cpp

## Purpose

`MachORewriteInstance.cpp` implements BOLT's Mach-O rewrite driver. It creates a `BinaryContext` for a Mach-O object, discovers functions and special regions, optionally reads profile data, builds and optimizes CFGs, emits rewritten code into a temporary object, links it with JITLink, and patches the original Mach-O bytes to produce the output executable.

## Important APIs and Data Structures

- `MachORewriteInstance::create()` constructs the instance and returns `Expected<std::unique_ptr<MachORewriteInstance>>`.
- The constructor initializes `BinaryContext`, target support, relocation architecture, DWARF context, and optional instrumentation runtime.
- Profile methods wrap `DataReader`: `setProfile()`, `preprocessProfileData()`, `processProfileDataPreCFG()`, and `processProfileData()`.
- `readSpecialSections()` registers Mach-O sections in `BinaryContext`.
- `DataInCodeRegion`, `readDataInCode()`, and `readStartAddress()` extract Mach-O load-command metadata.
- `discoverFileObjects()` creates `BinaryFunction` objects from function symbols and marks non-simple cases.
- `runOptimizationPasses()` configures the BOLT function pass manager.
- `emitAndLink()` emits a BOLT object and links it through `ExecutableFileMemoryManager` and `JITLinkLinker`.
- `rewriteFile()` writes the final output by patching function and instrumentation bytes.

## Control Flow

`run()` is the top-level pipeline: adjust Mach-O-specific options, register sections, discover functions, preprocess profile data, disassemble simple functions, read pre-CFG profile data, build CFGs, read full profile data, postprocess CFGs, run optimization passes, emit/link, and rewrite the file.

Function discovery sorts function symbols by address, uniquifies local names, derives sizes from the next non-alias symbol or section end, creates or augments `BinaryFunction` records, and marks zero-sized or data-in-code functions non-simple. Disassembly, CFG construction, and postprocessing then operate only on simple functions.

Emission writes a temporary `.bolt.o`, creates an in-memory object, and links it. `mapCodeSections()` maps emitted functions to either original output addresses or instrumentation-reserved space and records image addresses and sizes. `rewriteFile()` starts from the original file contents and overwrites simple emitted functions, injected functions, and known instrumentation sections.

## Dependencies

The file depends on Mach-O object APIs, BOLT core context/function/emitter classes, profile reading, function passes, instrumentation runtime support, `ExecutableFileMemoryManager`, `JITLinkLinker`, LLVM object streaming, filesystem utilities, and command-line options.

## Integration Points

This is the Mach-O-specific orchestration layer for the broader BOLT pipeline. It connects symbol discovery to `BinaryFunction`, profile data to CFGs, function passes to emission, JITLink section mapping to image addresses, and final file writing to the original Mach-O layout. Instrumentation support integrates through runtime-library section names such as `__counters`, `__tables`, and prefixed `I__*` sections.

## Risks

The implementation has several Mach-O-specific assumptions: function symbols drive discovery, data-in-code regions force functions non-simple, instrumentation section names are hard-coded, and runtime library linking is noted as TODO. Rewriting only overwrites in-place unless instrumentation provides reserved space, so functions that grow beyond their maximum size are skipped when not instrumenting. The duplicated `if (Type == SymbolRef::ST_Function)` and duplicated lambda line in the visible source are suspicious but do not change the intended high-level flow. Non-simple functions and middle-of-section metadata must remain untouched to avoid corrupting the file.

## Test and Build Signals

Tests should cover Mach-O binaries with global and local function symbols, aliases, zero-sized symbols, data-in-code entries, `LC_MAIN`, profile input, instrumentation on and off, functions that grow too large, and injected functions. Runtime signals include section-printing output, disassembly/CFG prints under options, warnings for symbols without sections, and successful output permission setting. Build signals include successful linkage against Mach-O object, BOLT pass, streamer, and JITLink interfaces.
