# Research: sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFStreamer.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/llvm/include/llvm/Config/TargetExegesis.def.in`
Purpose: CMake-generated macro list of targets that support `llvm-exegesis` in this build.

Key symbols/config: requires caller-defined `LLVM_EXEGESIS(TargetName)`, expands `@LLVM_ENUM_EXEGESIS@`, then undefines the macro to avoid leakage. Dependency/integration: included by consumers that want build-time target enumeration without hardcoding target names. Risks/study notes: comments contain typos (`EXEGISIS`, `exegsis`), but the real contract is the macro name and generated substitution token.

## `sources/llvm-project/llvm/include/llvm/Config/TargetMCAs.def.in`
Purpose: generated enumerator for targets with TargetMCA support.

Key symbols/config: caller must define `LLVM_TARGETMCA(TargetName)`; CMake fills `@LLVM_ENUM_TARGETMCAS@`. Integration role: same X-macro pattern as other LLVM target lists, likely used by `llvm-mca` registration/init code. Risks/study notes: comment formatting is inconsistent, but the API surface is just the macro gate plus generated expansion.

## `sources/llvm-project/llvm/include/llvm/Config/Targets.def.in`
Purpose: generated master target list for all target architectures built into LLVM.

Key symbols/config: requires `LLVM_TARGET(TargetName)`, expands `@LLVM_ENUM_TARGETS@`, then undefines the macro. Dependencies/integration: central X-macro source for target registration/init code across tools and libraries. Risks/study notes: template is intentionally tiny; real behavior is determined entirely by CMake substitution at configure time.

## `sources/llvm-project/llvm/include/llvm/Config/Targets.h.cmake`
Purpose: generated feature-test header exposing per-target availability as preprocessor constants.

Key symbols/config: `LLVM_HAS_<TARGET>_TARGET` for each supported backend via `#cmakedefine01`. Integration role: lets source selectively compile target-specific code without parsing target lists. Risks/study notes: this is compile-time configuration only; consumers must not treat `1` as runtime availability beyond the built binary.

## `sources/llvm-project/llvm/include/llvm/Config/abi-breaking.h.cmake`
Purpose: generated ABI-compatibility gate for LLVM public headers.

Key symbols/config: `LLVM_ENABLE_ABI_BREAKING_CHECKS`, `LLVM_ENABLE_REVERSE_ITERATION`, export macro selection via `ABI_BREAKING_EXPORT_ABI`, and link-time mismatch enforcement using either MSVC `#pragma detect_mismatch` or weak-symbol probes (`EnableABIBreakingChecks` / `DisableABIBreakingChecks`). Dependencies/integration: includes `llvm-config.h`; shared-library export rules vary by platform and `LLVM_ENABLE_LLVM_EXPORT_ANNOTATIONS`. Risks/study notes: this file directly affects C++ ABI and link compatibility; disabling enforcement via `LLVM_DISABLE_ABI_BREAKING_CHECKS_ENFORCING` is a deliberate escape hatch for header-only ADT use.

## `sources/llvm-project/llvm/include/llvm/Config/config.h.cmake`
Purpose: private generated platform/configuration header for LLVM source-tree internals.

Key symbols/config: hundreds of `HAVE_*`, `ENABLE_*`, package/version/plugin-extension macros, plus `BUG_REPORT_URL`, `HOST_LINK_VERSION`, `LLVM_TARGET_TRIPLE_ENV`, coverage/signpost toggles. Dependencies/integration: includes exported `llvm-config.h`, then adds lower-level host capability probes used by support/runtime code. Risks/study notes: explicitly marked private; code outside the LLVM source tree should prefer `llvm-config.h` rather than depending on these unstable build probes.

## `sources/llvm-project/llvm/include/llvm/Config/llvm-config.h.cmake`
Purpose: generated exported configuration header safe for public and C API consumers.

Key symbols/config: target triple macros, native target initializer macro names, version numbers, threading/atomics/compression toggles, build/shared-library/export flags, telemetry/CAS/debugloc toggles. Integration role: canonical public build-configuration surface used across LLVM headers and tools. Risks/study notes: several macros expand to identifiers like `LLVMInitialize${LLVM_NATIVE_ARCH}Target`; consumers must treat them as configuration-time generated symbols, not strings.

## `sources/llvm-project/llvm/include/llvm/DTLTO/DTLTO.h`
Purpose: declares `llvm::lto::DTLTO`, a ThinLTO-oriented `LTO` subclass that prepares inputs for distributed backend compilation.

Key symbols/config: constructor takes normal `LTO` config plus `LinkerOutputFile` and `SaveTemps`; overrides `addInput`, `serializeInputsForDistribution`, and `cleanup`; tracks `InputFiles`, `ArchiveIsThinCache`, normalized module IDs via `BumpPtrAllocator`/`StringSaver`. Dependencies/integration: builds on `llvm/LTO/LTO.h` and plugs into the existing LTO pipeline, especially archive/FatLTO handling. Risks/study notes: module ID rewriting and temp-file lifecycle are core correctness points, especially for Windows path normalization and remote executability.

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIAnalysis.h`
Purpose: per-instruction DWARF CFI validator with a deliberately simplified rule model.

Key symbols/config: constructor takes `MCContext`, `MCInstrInfo`, EH mode, and prologue directives; `update` consumes one `MCInst` plus associated `MCCFIInstruction`s; helpers `checkRegDiff` and `checkCFADiff` compare previous/next `dwarf::UnwindRow`s against written registers. Dependencies/integration: uses MC layer metadata, `DWARFCFIState`, and DWARF unwind-table abstractions. Risks/study notes: comments clearly limit the analysis to register-modification awareness; warnings vs errors hinge on structural/offset changes, so false positives/negatives are possible for more semantic unwind effects.

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.h`
Purpose: receiver implementation that applies `DWARFCFIAnalysis` frame-by-frame over a function stream.

Key symbols/config: derives from `CFIFunctionFrameReceiver`, owns `SmallVector<DWARFCFIAnalysis> UIAs`, and exposes `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`, plus a destructor with invariant checking. Dependencies/integration: intended consumer of `CFIFunctionFrameStreamer`; errors and warnings flow through `MCContext`. Risks/study notes: stacked analyzer storage suggests nested/interleaved frame support mirroring streamer behavior; destructor assertions enforce balanced frame lifecycle.

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameReceiver.h`
Purpose: abstract callback interface for consuming DWARF function-frame streams.

Key symbols/config: three overridable hooks: `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`; stores `MCContext &Context`; copy operations deleted. Dependencies/integration: `DWARFCFIFunctionFrameStreamer` pushes parsed frame boundaries and instruction/directive bundles through this interface. Risks/study notes: default hook implementations are no-ops, so missing overrides silently discard data.

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.h`
Purpose: specialized `MCStreamer` that segments instruction/CFI output into `.cfi_startproc`/`.cfi_endproc` frames and forwards them to a receiver.

Key symbols/config: overrides `emitInstruction`, `emitCFIStartProcImpl`, `emitCFIEndProcImpl`; uses stack-like vectors `LastInstructions`, `LastDirectiveIndices`, `FrameIndices`; `updateReceiver` flushes pending instruction plus directives. Dependencies/integration: built atop `MCStreamer` internals and a `CFIFunctionFrameReceiver`; assumes nested frame structure matches `MCStreamer` DWARF frame stacks. Risks/study notes: assertions guard misuse outside an active frame; buffering the “last instruction” means ordering is subtle and worth tracing during implementation review.

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIState.h`
Purpose: mutable wrapper around a current unwind row updated only by CFI directives.

Key symbols/config: `getCurrentUnwindRow`, `update(const MCCFIInstruction&)`, internal `convert(MCCFIInstruction)` to `dwarf::CFIProgram`; state held as `dwarf::UnwindRow Row`, `MCContext *Context`, `IsInitiated`. Dependencies/integration: supports `DWARFCFIAnalysis` by abstracting directive application and diagnostic emission. Risks/study notes: unsupported or invalid directives are ignored after reporting, so callers must tolerate unchanged state.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/AddressesMap.h`
Purpose: abstract interface for mapping source DWARF addresses/relocations to live linked addresses during DWARF linking.

Key symbols/config: virtual APIs for relocation validity, expression/subprogram adjustment lookup, relocation application/preservation, unit-offset updates, optional install-name and assembly-range support. `getVariableRelocAdjustment` is implemented here and parses `DW_AT_location` `exprloc` blocks, checking for address-bearing DWARF ops including `DW_OP_addr`, `DW_OP_addrx`, `DW_OP_constx`, and TLS-adjacent constants. Dependencies/integration: core dependency of both classic and parallel DWARF linkers. Risks/study notes: loclist-class attributes are explicitly unsupported in this helper; it returns both “has address op” and optional live relocation, which callers must interpret carefully.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFLinker.h`
Purpose: classic monolithic DWARF linker API and core algorithm driver.

Key symbols/config: defines `DwarfEmitter` output interface, `DWARFLinker` implementation, worklist machinery (`WorklistItemType`, `WorklistItem`), linker options, ODR/clang-module handling, DIE discovery/cloning, accelerator emission, range/location/frame patching, and per-object `LinkContext`. Dependencies/integration: sits between `DWARFFile`/`AddressesMap` inputs and a `DwarfEmitter` such as `DwarfStreamer`; heavily depends on `CompileUnit`, `DeclContextTree`, DIE/line/range/location DWARF APIs. Risks/study notes: this header exposes the full pipeline shape; especially important are two-phase keep-analysis vs clone/emit, inter-CU reference handling, and ODR canonicalization via artificial type ownership.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFLinkerCompileUnit.h`
Purpose: per-compile-unit state container spanning original DWARF, cloned output DIEs, patch lists, ranges, and accelerator entries.

Key symbols/config: `DIEInfo` bitfield tracks keep/prune/incomplete/module/reference state plus `AddrAdjust` and `Clone`; `PatchLocation` rewrites integer DIE attributes; methods manage forward references, range/location/stm-seq patch recording, function/label PCs, and accelerator accumulation. Dependencies/integration: central mutable object used by `DWARFLinker` analysis and `DIECloner` emission. Risks/study notes: comments note unsupported mixed loclist/exprloc address cases; `createOutputDIE` propagates debug section offset for correct `DW_FORM_ref_addr` computation.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFLinkerDeclContext.h`
Purpose: ODR-uniquing support based on declaration-context identity rather than explicit tree maps.

Key symbols/config: `CachedPathResolver` memoizes parent realpaths; `DeclContext` stores qualified-name hash, line, byte size, tag, file/name uniqueness keys, canonical DIE offset, and last-seen DIE; `DeclContextTree` provides `getChildDeclContext` backed by a `DenseSet` keyed by `DeclMapInfo`. Dependencies/integration: used by classic linker type deduplication and module scope handling. Risks/study notes: equality relies on interned string-pointer identity for `NameForUniquing` and `File`, so string interning discipline matters.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DwarfStreamer.h`
Purpose: concrete `DwarfEmitter` implementation that serializes linked DWARF via LLVM MC/AsmPrinter infrastructure.

Key symbols/config: creation/init around target triple and output file type; implements section emission, abbrevs/strings/addr/range/loc/macro/frame/pub/debug_names output, line-table emission helpers, and section-size accounting. Dependencies/integration: output backend for classic `DWARFLinker`; owns MC layer objects (`MCContext`, `MCStreamer`, `AsmPrinter`, `TargetMachine`, etc.). Risks/study notes: this layer is where format limits become concrete (`clampSecOffset`); section-size counters are part of later offset patching and must stay consistent with actual emission.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/DWARFFile.h`
Purpose: bundle for one input file’s `DWARFContext`, `AddressesMap`, and unload callback.

Key symbols/config: public fields `FileName`, `Dwarf`, `Addresses`, `UnloadFunc`; `unload()` resets both heavy objects then optionally notifies container owner. Dependencies/integration: basic unit passed into `DWARFLinkerBase` implementations. Risks/study notes: header notes asynchronous reading use; object lifetime after `unload()` is intentionally partial, so callers must not retain raw pointers into cleared state.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/DWARFLinkerBase.h`
Purpose: common interface and shared enums/types for DWARF linker implementations.

Key symbols/config: `DebugSectionKind` and `SectionNames`, `parseDebugTableName`, message/object-loader/verification callback typedefs, output file type and accelerator-table-kind enums, plus the abstract linker option surface. Dependencies/integration: base contract for classic and parallel linkers and for external drivers. Risks/study notes: the section-name table includes shortened Mach/Apple-style names like `"apple_namespac"` exactly as emitted; callers should use the enum helpers rather than open-coded strings.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/IndexedValuesMap.h`
Purpose: tiny utility that interns arbitrary values and assigns stable sequential indices.

Key symbols/config: `getValueIndex` inserts into `DenseMap<T,uint64_t>` and appends to `SmallVector<T>`; also exposes `getValues`, `clear`, `empty`. Dependencies/integration: used in DWARF linking for indexed pools such as address/string-offset tables. Risks/study notes: ordering is insertion-defined, so deterministic upstream traversal matters if output stability is required.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Parallel/DWARFLinker.h`
Purpose: abstract interface for the newer parallel DWARF linker variant.

Key symbols/config: `SectionDescriptorBase` describes produced section kind, DWARF form params, endianness, and contents; `SectionHandlerTy` consumes generated sections; `DWARFLinker::setOutputDWARFHandler` installs the sink. Dependencies/integration: extends `DWARFLinkerBase` and shifts output from MC emission to section objects. Risks/study notes: header comment documents the whole parallel pipeline, including per-CU isolation, inter-CU second-pass handling, and artificial type-table CU for ODR deduplication.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/StringPool.h`
Purpose: concurrent string interning pool for DWARF linker paths/strings.

Key symbols/config: `StringEntry` alias, `StringPoolEntryInfo` hash/equality/create hooks using `xxh3_64bits`, and `StringPool` as a `ConcurrentHashTableByPtr` backed by `PerThreadBumpPtrAllocator`. Dependencies/integration: meant for parallel linker workloads where cross-thread interning is needed without coarse locking. Risks/study notes: `clear()` only resets allocator state; callers must ensure no live `StringRef`s into pool storage remain.

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Utils.h`
Purpose: shared helper utilities for DWARF linker implementations.

Key symbols/config: `buildStmtSeqOffsetToFirstRowIndex` reconstructs line-table sequence starts for `DW_AT_LLVM_stmt_sequence` patching; `finiteLoop` guards supposedly bounded iteration; path helpers guess Xcode developer dirs, detect toolchains, and test Windows/POSIX absoluteness. Dependencies/integration: supports both classic and parallel linkers, especially line-table rewriting and Swift/Xcode path heuristics. Risks/study notes: `finiteLoop` returning `"Infinite recursion"` is a generic safeguard; callers should reserve it for logic that should terminate well below the default `100000`.

## `sources/llvm-project/llvm/include/llvm/DWP/DWP.h`
Purpose: public API and core data structures for merging split DWARF `.dwo` inputs into a `.dwp`.

Key symbols/config: enums for CU-index overflow policy, `.debug_str_offsets` promotion, DWP section IDs; `DWPWriter` does direct ELF/WASM emission with zero-copy section chunks plus buffered inline data; `DWPStringPool`, `UnitIndexEntry`, `InfoSectionUnitHeader`, `CompileUnitIdentifiers`, `write(...)`, and `parseInfoSectionUnitHeader(...)`. Dependencies/integration: depends on DWARF unit index/context/object file APIs and bypasses MC for scale. Risks/study notes: explicit zero-copy chunking is performance-critical; `SectionData::flushBuffer` preserves interleaving correctness between copied integers and referenced input slices.

## `sources/llvm-project/llvm/include/llvm/DWP/DWPError.h`
Purpose: custom `ErrorInfo` type for DWP-specific failures.

Key symbols/config: `DWPError` stores a string, logs it, and declares static `ID`; `convertToErrorCode()` is intentionally unimplemented and calls `llvm_unreachable`. Dependencies/integration: used with LLVM `Error` transport rather than `std::error_code`. Risks/study notes: callers must not expect conversion to ordinary error codes.

## `sources/llvm-project/llvm/include/llvm/DWP/ELFWriter.h`
Purpose: shared low-level helpers for writing ELF headers/section headers.

Key symbols/config: `ELF::writeHeader(...)` and `ELF::writeSectionHeader(...)` serialize `Elf{32,64}_Ehdr` and `Elf{32,64}_Shdr` equivalents using `support::endian::Writer`. Dependencies/integration: shared by DWP direct writer and MC ELF object writing. Risks/study notes: interface is intentionally structural and assumes caller computes offsets/counts correctly.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.def`
Purpose: X-macro list of BTF kind IDs.

Key symbols/config: caller must define `HANDLE_BTF_KIND`; file enumerates kinds `UNKN` through `ENUM64`, then undefines the macro. Dependencies/integration: consumed by `BTF.h` to define `TypeKinds`. Risks/study notes: IDs must track Linux kernel BTF ABI; this file is the canonical local mapping point.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.h`
Purpose: structural definition of `.BTF` and `.BTF.ext` binary layout.

Key symbols/config: header structs (`Header`, `ExtHeader`), constant sizes, `TypeKinds`, bit flags, record structs for enums/arrays/members/params/func info/line info/field relocations, relocation kind enum, and typed `TrailingObjects` wrappers (`ArrayType`, `StructType`, `EnumType`, `Enum64Type`). Dependencies/integration: core ABI contract for BPF backend emission and consumers like the parser/objdump context. Risks/study notes: many layouts depend on `CommonType::Info` bit packing and `getVlen()`; consumers must respect exact byte sizes and kind-specific tails.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFContext.h`
Purpose: `DIContext` adapter exposing BTF line info to generic debug-info consumers such as `llvm-objdump`.

Key symbols/config: owns a `BTFParser`, overrides line-info/inlining/local queries, leaves `dump()` intentionally inert for DWARF-style `--dwarf` requests, and provides static `create`. Dependencies/integration: bridges object-file BTF data into LLVM’s debugger-style `DIContext` abstraction. Risks/study notes: only line/local-style queries are meaningful here; the no-op `dump()` documents a feature gap rather than an error.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFParser.h`
Purpose: parser and query engine for `.BTF` and `.BTF.ext`.

Key symbols/config: stores string table, native-endian copied type buffer, per-section sorted line/reloc vectors, and `Types` indexed by BTF type ID; exposes lookup/query methods and selective `ParseOptions`. Dependencies/integration: used by `BTFContext` and any consumer needing BTF symbolization or relocation display. Risks/study notes: parser guarantees incomplete-but-not-invalid state on error, so downstream queries may legitimately return partial answers after a failed parse.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/AppendingTypeTableBuilder.h`
Purpose: mutable in-memory CodeView type stream builder that appends records and implements `TypeCollection`.

Key symbols/config: uses `BumpPtrAllocator`, `SimpleTypeSerializer`, and `SeenRecords`; supports iteration/lookups/replacement plus `insertRecordBytes`, `insertRecord`, and templated `writeLeafType`. Dependencies/integration: utility for generating or rewriting `.debug$T`/PDB type streams, including continuation records. Risks/study notes: indices are implicit by append order (`nextTypeIndex()`), so replacement vs insertion semantics matter for stable type references.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CVRecord.h`
Purpose: lightweight fat-pointer abstraction over CodeView type or symbol records.

Key symbols/config: template `CVRecord<Kind>` exposes `length`, `kind`, raw `data`, `content`; typedefs `CVType` and `CVSymbol`; helpers `forEachCodeViewRecord` and `readCVRecordFromStream`; `VarStreamArrayExtractor` specialization reads variable-length records. Dependencies/integration: foundational parsing utility for CodeView visitors and stream containers. Risks/study notes: `kind()` returns zero on undersized data, so callers can cheaply detect invalid records without dereferencing malformed prefixes.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CVSymbolVisitor.h`
Purpose: visitor driver for CodeView symbol records and symbol streams.

Key symbols/config: `FilterOptions` supports offset and parent/child recursion-depth filtering; methods visit one record or an entire `CVSymbolArray`, optionally with initial offset or filtering. Dependencies/integration: delegates actual handling to `SymbolVisitorCallbacks`. Risks/study notes: filtering support implies traversal logic understands lexical nesting/offset structure, so callback consumers should preserve stream order assumptions.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CVTypeVisitor.h`
Purpose: free-function visitor entry points for CodeView type and member records.

Key symbols/config: `VisitorDataSource` distinguishes bytes-present vs externally supplied record bytes; overloads cover single type/member records, field-list member streams, `CVTypeArray`, ranges, and generic `TypeCollection`. Dependencies/integration: central dispatch layer for `TypeVisitorCallbacks` implementations. Risks/study notes: data-source mode is important for PDB/type-collection cases where the visitor must lazily fetch bytes.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeView.h`
Purpose: master CodeView constants/types header.

Key symbols/config: enums for type/symbol record kinds, CPU/language/calling convention/class/member/pointer/procedure/register metadata, debug subsection kinds, frame/jump/checksum structures, and helper APIs like `decodeFramePtrReg`, `encodeFramePtrReg`, `alignOf`. Dependencies/integration: shared ABI vocabulary across all CodeView readers, writers, visitors, and stream builders. Risks/study notes: multiple enums duplicate official CV names and LLVM-friendly aliases; `.def` includes are the source of truth for large record/register sets.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewError.h`
Purpose: error category and `ErrorInfo` wrapper for CodeView parsing/serialization failures.

Key symbols/config: `cv_error_code` enum, `CVErrorCategory()`, `make_error_code`, and `CodeViewError` inheriting from `StringError` with static `ID`. Dependencies/integration: standard LLVM error transport for CodeView APIs. Risks/study notes: this supports both structured codes and richer string-based errors; callers can pattern-match either layer.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewLanguages.def`
Purpose: X-macro source for CodeView source-language IDs.

Key symbols/config: `CV_LANGUAGE(NAME, ID)` entries including mainstream languages plus LLVM-specific compatibility entries `D` and `OldSwift`; undefines `CV_LANGUAGE` at end. Dependencies/integration: included by `CodeView.h` to populate `SourceLanguage`. Risks/study notes: comments explicitly note mismatches with Microsoft’s official enum coverage.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewRecordIO.h`
Purpose: bidirectional record mapper for CodeView binary structs, with a third “streaming to asm” mode.

Key symbols/config: `CodeViewRecordStreamer` interface; `CodeViewRecordIO` wraps `BinaryStreamReader`, `BinaryStreamWriter`, or streamer; supports record limits, integer/enum/object/string/GUID/vector mapping, encoded integer codecs, tail parsing, alignment/padding, and verbose comments. Dependencies/integration: core serialization/deserialization layer used by many CodeView record mappers. Risks/study notes: mode-dependent behavior is subtle; `beginRecord`/`endRecord` and `RecordLimit` enforce size discipline when parsing nested/variable-length records.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewRegisters.def`
Purpose: X-macro list of CodeView register IDs across supported architectures.

Key symbols/config: requires one or more register-set selection macros (`CV_REGISTERS_ALL`, `..._X86`, `..._ARM`, `..._ARM64`, `..._MIPS`); enumerates shared, x86/x64, ARM, ARM64, and MIPS registers, with macro push/pop around conflicting host macros. Dependencies/integration: included by `CodeView.h` to build `RegisterId`. Risks/study notes: names intentionally preserve official ambiguities like `AMD64_YMM0`; consumers should not assume one contiguous namespace per architecture.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewSymbols.def`
Purpose: X-macro list of CodeView symbol record IDs plus typed-record aliases.

Key symbols/config: macros `CV_SYMBOL`, `SYMBOL_RECORD`, `SYMBOL_RECORD_ALIAS`; enumerates legacy and modern symbol kinds, including aliased typed records like `ProcSym`, `LocalSym`, `DataSym`, `ScopeEndSym`. Dependencies/integration: feeds both raw `SymbolKind` enums and visitor/mapper typed dispatch tables. Risks/study notes: many records are historical; the alias macros show which kinds LLVM treats as structurally identical.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewTypes.def`
Purpose: X-macro source for CodeView type and member record IDs.

Key symbols/config: separates `TYPE_RECORD`, `TYPE_RECORD_ALIAS`, `MEMBER_RECORD`, and alias variants; covers modern typed records, legacy 16-bit/st records, ID records, numeric leaves, and padding codes. Dependencies/integration: used by `CodeView.h` and typed record machinery for enum generation and dispatch. Risks/study notes: field-list member records are not generally length-prefixed; this distinction is encoded here and matters for parsers like `CVTypeVisitor`.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/ContinuationRecordBuilder.h`
Purpose: builder for CodeView records that must be split into continuation segments, such as field lists and method overload lists.

Key symbols/config: `ContinuationRecordKind`, tracked `SegmentOffsets`, `AppendingBinaryByteStream Buffer`, `TypeRecordMapping`, `InjectedSegmentBytes`; API is `begin`, templated `writeMemberType`, and `end(TypeIndex) -> vector<CVType>`. Dependencies/integration: works with `AppendingTypeTableBuilder` and CodeView type-record mapping. Risks/study notes: continuation generation depends on segment-size accounting and synthetic “continuation” references, so offset math is the core implementation concern.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/DebugChecksumsSubsection.h`
Purpose: read/write support for the CodeView file-checksum debug subsection.

Key symbols/config: `FileChecksumEntry`, `VarStreamArrayExtractor` specialization, read-only `DebugChecksumsSubsectionRef`, and mutable `DebugChecksumsSubsection` that interns filenames through `DebugStringTableSubsection`, stores checksum entries, calculates serialized size, and maps file names to checksum offsets. Dependencies/integration: used in `.debug$S` subsection construction and parsing. Risks/study notes: serialized-size bookkeeping and filename-offset mapping are central because later line tables refer to checksum-subsection offsets, not raw strings.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/DebugCrossExSubsection.h`
Purpose: read/write support for CodeView cross-module export mappings.

Key symbols/config: `DebugCrossModuleExportsSubsectionRef` parses a fixed array of `CrossModuleExport`; mutable `DebugCrossModuleExportsSubsection` stores mappings in `std::map<uint32_t,uint32_t>` and serializes them. Dependencies/integration: models the `CrossScopeExports` subsection used for cross-PDB/module ID reconciliation. Risks/study notes: ordered `std::map` implies deterministic output ordering, which is usually desirable for debug-info reproducibility.
