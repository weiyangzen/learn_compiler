# Research: sources/llvm-project/bolt/lib/Rewrite/RewriteInstance.cpp

## Purpose

`RewriteInstance.cpp` is the central ELF rewriting driver for BOLT. It constructs the `BinaryContext`, discovers the input binary's storage, sections, symbols, functions, relocations, metadata, profile data, debug data, and runtime-library requirements, then emits optimized code and patches the final ELF file. It coordinates the whole rewrite pipeline from input object inspection through function CFG construction, optimization passes, JITLink placement, metadata finalization, and final output file rewriting.

## Important APIs and Data Structures

- `RewriteInstance::create` and the constructor validate little-endian ELF32/ELF64 inputs, create `BinaryContext`, initialize target support, allocate `BoltAddressTranslation`, optionally create a `DWARFRewriter`, and select either `InstrumentationRuntimeLibrary` or `HugifyRuntimeLibrary`.
- `RewriteInstance::run` is the high-level orchestration API. It sequences discovery, metadata, profile, disassembly, CFG, optimization, emission, runtime hook updates, and final file writing.
- `BinaryContext` is the shared state container for sections, binary functions, relocations, segment information, target-specific builders, debug context, runtime library, and output streams.
- `BinaryFunction` is the main per-function unit created from symbols and FDEs, then disassembled, annotated, converted to CFG, optimized, emitted, and remapped.
- `BinarySection`, `SegmentInfo`, `Relocation`, `CFIReaderWriter`, `BoltAddressTranslation`, `DWARFRewriter`, `BinaryFunctionPassManager`, `JITLinkLinker`, and `ExecutableFileMemoryManager` are the major collaborating structures.
- Command-line options in `namespace opts` control relocation mode, function selection, lite mode, runtime-library hooks, BOLT info/BAT sections, debug updates, hot text, printing, graph dumping, stripping tolerance, allocation VMA, and old-code trapping.

## Control Flow

The constructor establishes architecture and file-level context: it checks ELF support, detects PIC/shared-object inputs, reads RISC-V features when needed, creates `BinaryContext`, initializes the target `MCPlusBuilder`, creates BAT/debug helpers, and installs a runtime library when `-instrument` or `-hugify` is active.

`run()` performs the main pipeline:

1. Print target/version information and read print-selection options.
2. `discoverStorage()` scans program headers and sections, records load segment ranges, old `.text` location, first free allocation address/offset, Linux-kernel detection, fixed-load/PIC implications, and reserves space for a new program header table when needed.
3. `readSpecialSections()` registers all input sections, marks GNU_RELRO sections, detects debug info, relocation availability, BAT, `.eh_frame`, stripped binaries, and dynamic metadata.
4. `adjustCommandLineOptions()` validates and normalizes options based on architecture, relocation mode, runtime library requirements, hot text, strict/lite compatibility, instrumentation constraints, and output alignment.
5. `discoverFileObjects()` classifies symbols, creates `BinaryData` and `BinaryFunction` entries, processes FDE-derived functions, disassembles PLT stubs, handles AArch64/RISC-V code/data markers and constant islands, reads relocations, registers split-function fragments, and discovers BOLT reserved space.
6. Runtime init/fini hook targets are discovered for dynamic instrumentation builds.
7. Profile data is preprocessed, function selection/lite filtering is applied, debug info is prepared, functions are disassembled, metadata pre-CFG finalizers run, CFGs are built, profile is attached, BAT input metadata may be saved, and functions are post-processed.
8. Diff-only or binary-analysis modes can return early; otherwise sections are preregistered, optimization passes run, metadata is finalized before emission, and `emitAndLink()` emits code to an in-memory object and maps it with JITLink.
9. Metadata is updated after emission, runtime init/fini relocations are patched for instrumentation when needed, and `rewriteFile()` creates the final ELF unless output is `/dev/null`.

`emitAndLink()` creates an `MCStreamer`, optionally relocates `.eh_frame`, emits the `BinaryContext`, loads the generated object through `JITLinkLinker`, maps file/code/allocatable sections, updates function output values, updates line-table offsets, links the selected runtime library, and restores function section names after temporary emission sections are no longer needed.

`rewriteFile()` copies the original allocatable image, applies in-place function rewrites when applicable, optionally traps old code, writes finalized allocatable sections, flushes pending relocations, generates `.eh_frame_hdr`, adds/encodes BAT, patches program headers, symbol tables, notes, dynamic relocations, GOT, `.dynamic`, and section headers.

## Dependencies

This file depends heavily on BOLT core, passes, profile, rewrite, runtime, and utility components: `BinaryContext`, `BinaryFunction`, `BinarySection`, `Relocation`, `DebugData`, `Exceptions`, `BinaryEmitter`, `BinaryPassManager`, `DWARFRewriter`, `MetadataRewriters`, `JITLinkLinker`, `ExecutableFileMemoryManager`, `InstrumentationRuntimeLibrary`, `HugifyRuntimeLibrary`, profile readers/writers, BAT, cache metrics, ICF, reorder functions, and pointer-auth gadget scanners.

LLVM dependencies include ELF object access, DWARF contexts/debug frame parsing, MC target components, JITLink-related linking, command-line support, timers, filesystem utilities, string tables, data extractors, and raw streams.

## Integration Points

- `createSDTRewriter`, `createBuildIDRewriter`, `createPseudoProbeRewriter`, `createRSeqRewriter`, `createGNUPropertyRewriter`, and `createLinuxKernelRewriter` are registered through `initializeMetadataManager()`. `SDTRewriter.cpp` is therefore invoked from this file's metadata stages.
- `HugifyRuntimeLibrary.cpp` is selected by the constructor when `opts::Hugify` is enabled. Its option adjustment runs from `adjustCommandLineOptions()`, and its archive is linked from `emitAndLink()`.
- Runtime-library init/fini addresses are integrated into ELF entry point, `.init_array`, `.fini_array`, `DT_INIT`, or `DT_FINI` paths depending on `opts::RuntimeLibInitHook`.
- Profile readers feed `preprocessProfileData()`, `processProfileDataPreCFG()`, and `processProfileData()`, while BAT allows profile reuse across already-BOLTed binaries.
- `BinaryFunctionPassManager::runAllPasses` is the optimization integration boundary after CFG/profile construction and before emission.
- Final ELF patching integrates with `BinarySection` patchers, relocation lists, symbol tables, program headers, dynamic sections, GOT entries, and note sections.

## Risks

- The file is responsible for many ELF invariants at once: program header placement, section offsets, virtual addresses, relocation formats, dynamic table entries, symbol table rewriting, and segment permissions. Small ordering mistakes can produce load-time failures.
- Relocation mode gates many features. Function reordering, safe ICF, strict behavior, old text use, and AArch64/RISC-V handling all depend on correct relocation detection.
- Function discovery relies on symbol tables, FDEs, marker symbols, section membership, and duplicate-name rules. Stripped or malformed binaries can lead to missed functions or incorrect function boundaries.
- Runtime-library linking mutates layout and entry/fini hooks. Instrumentation and hugify require specific segment permissions, entry point knowledge, and hot-text behavior.
- Debug-info updating is optional and rejects compressed debug sections; when disabled, debug info may be stripped.
- The code contains architecture-specific behavior for x86, AArch64, RISC-V, and Linux kernel binaries. Adding features without checking these paths risks regressions.
- `exit(1)` is used in many fatal paths instead of propagating `Error`, so callers cannot always recover.

## Test and Build Signals

- Build signal: this file compiles into the BOLT rewrite library and directly references many BOLT and LLVM components; missing declarations or changed interfaces should surface as compile/link failures.
- Runtime smoke signals include `BOLT-INFO` messages for architecture, version, allocation addresses, relocation mode, lite mode, metadata/profile processing, cache metrics, and final section printing.
- Negative test signals are explicit `BOLT-ERROR` cases for unsupported ELF formats, stripped binaries without permission, missing relocations in relocation mode, sanitizer/coverage inputs, bad symbol uniqueness, unsupported option combinations, RV32 unsupported binaries, and invalid reserved-space sizing.
- Functional tests should cover relocation and non-relocation rewrites, profile input, BAT input/output, debug update, instrumentation runtime hooks, hugify mode, PLT disassembly, split functions, old text, stripped input handling, and final ELF loadability.
