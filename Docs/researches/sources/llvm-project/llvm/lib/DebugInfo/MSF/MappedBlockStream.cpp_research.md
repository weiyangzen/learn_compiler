# Research: sources/llvm-project/llvm/lib/DebugInfo/MSF/MappedBlockStream.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Readers/LVDWARFReader.cpp`
Purpose: core DWARF-to-LogicalView translator for ELF/Mach-O/Wasm, building `LVScope`/`LVSymbol`/`LVType` trees, line tables, ranges, and locations. Key symbols: `processOneAttribute`, `processOneDie`, `traverseDieAndChildren`, `createScopes`, `processLocationList`, `updateReference`, `mapRangeAddress`; heavy use of `DWARFDie`, `DWARFFormValue`, `DWARFContext`, and LogicalView element state like `CurrentElement`, `CurrentScope`, `CompileUnit`. Dependencies/integration: LLVM DWARF readers, object-file APIs, `LVReader` base behavior, section/range tables, target register info, Wasm code-section offset handling, split-DWARF skeleton/non-skeleton coordination. Risks/study notes: many format-dependent edge cases are embedded here (`DW_FORM_*`, `DW_AT_*`, tombstones, DWARF5 file indexing, `DW_FORM_loclistx`, comdat/linkage-name recovery); `updateReference` contains an explicit FIXME about assuming at most one reference/type attribute per DIE; there is subtle inclusive/exclusive high-PC adjustment logic that matters for downstream range comparisons.

## `sources/llvm-project/llvm/lib/DebugInfo/MSF/CMakeLists.txt`
Purpose: builds the `LLVMDebugInfoMSF` component from `MappedBlockStream.cpp`, `MSFBuilder.cpp`, `MSFCommon.cpp`, and `MSFError.cpp`. Important configuration: exports headers from `llvm/DebugInfo/MSF` and links only against `Support`. Integration role: this is the low-level multi-stream file substrate later consumed by PDB native code (`DebugInfoPDB` links `DebugInfoMSF`). Study note: very small build surface, so ABI-relevant changes in these sources directly affect all native PDB readers/builders.

## `sources/llvm-project/llvm/lib/DebugInfo/MSF/MSFBuilder.cpp`
Purpose: constructs and serializes MSF/PDB container layout, including superblock, free-page map, directory, and arbitrary streams. Key symbols: `MSFBuilder::create`, `allocateBlocks`, `addStream`, `setStreamSize`, `generateLayout`, `commit`, plus reserved page constants (`kSuperBlockBlock`, FPM pages, block map page). Dependencies/integration: uses `MSFCommon` sizing helpers, `WritableMappedBlockStream` to materialize FPM/directory, `FileOutputBuffer` for final file emission, and `BumpPtrAllocator` to keep layout pointers stable. Risks/study notes: block-growth logic is delicate because crossing FPM intervals forces extra reserved pages; directory block-map overflow and max-file-size checks are explicit failure modes; `generateLayout`/`commit` are the main path to study for on-disk MSF structure.

## `sources/llvm-project/llvm/lib/DebugInfo/MSF/MSFCommon.cpp`
Purpose: shared MSF validation and free-page-map layout helpers. Key symbols: `validateSuperBlock` sanity-checks magic, block size, directory alignment, block-map location, and FPM location; `getFpmStreamLayout` computes the logical FPM stream blocks/length. Dependencies/integration: consumed by readers/builders that need consistent interpretation of the `SuperBlock` and FPM intervals. Risks/study notes: validation assumes directory block-map fits in one block, matching LLVM’s supported format subset rather than all imaginable MSF variants.

## `sources/llvm-project/llvm/lib/DebugInfo/MSF/MSFError.cpp`
Purpose: defines legacy `std::error_category` text for `msf_error_code` and anchors `MSFError`. Important symbols: `MSFErrorCategory`, `MSFErrCategory()`, `MSFError::ID`. Integration role: bridges old `error_code` style consumers during LLVM’s `llvm::Error` transition. Study note: message strings are the public-facing diagnostics for MSF builder/reader failures.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/CMakeLists.txt`
Purpose: assembles `LLVMDebugInfoPDB`, optionally including DIA-backed sources when `LLVM_ENABLE_DIA_SDK` is enabled, and always including native PDB implementations. Important configuration: conditional `find_package(DIASDK)`, `LIBPDB_ADDITIONAL_LIBRARIES`/header dirs, and link components `BinaryFormat`, `Object`, `Support`, `DebugInfoCodeView`, `DebugInfoMSF`. Integration role: this is the top-level build definition connecting generic PDB APIs, DIA adapters, and native PDB/MSF backends. Risk/study note: build feature gating means behavior and binary surface differ materially between DIA-enabled and non-DIA builds.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIADataStream.cpp`
Purpose: COM wrapper for `IDiaEnumDebugStreamData` exposed as `IPDBDataStream`. Key symbols: `getRecordCount`, `getName`, `getItemAtIndex`, `getNext`, `reset`. Dependencies/integration: depends on DIA COM APIs and `invokeBstrMethod` for UTF-16-to-UTF-8 conversion. Risk/study note: `getNext` appears suspicious, returning `false` on `S_OK` after filling the buffer, which looks inverted relative to the intended success path.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumDebugStreams.cpp`
Purpose: enumerator adapter from `IDiaEnumDebugStreams` to `IPDBEnumDataStreams`. Key symbols: `getChildCount`, `getChildAtIndex`, `getNext`, `reset`. Integration role: used by `DIASession::getDebugStreams()` to expose DIA debug streams through LLVM’s uniform PDB interfaces. Study note: thin wrapper; most correctness depends on COM return handling and ownership of `CComPtr`.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumFrameData.cpp`
Purpose: wraps `IDiaEnumFrameData` as `IPDBEnumFrameData`. Key symbols mirror other DIA enumerators and construct `DIAFrameData` items. Integration role: returned by `DIASession::getFrameData()`. Study note: this file is mechanical adapter code; the interesting behavior is in the underlying DIA provider.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumInjectedSources.cpp`
Purpose: wraps `IDiaEnumInjectedSources` as `IPDBEnumInjectedSources`. Key symbols: standard child-count/index/next/reset methods returning `DIAInjectedSource`. Integration role: used by `DIASession::getInjectedSources()`. Study note: no extra policy here beyond COM-to-LLVM object translation.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumLineNumbers.cpp`
Purpose: wraps `IDiaEnumLineNumbers` as `IPDBEnumLineNumbers`. Important symbols: enumerator methods returning `DIALineNumber`. Integration role: central to line-number queries from `DIASession` and inlinee-line lookup from `DIARawSymbol`. Study note: uniform enumerator pattern makes these easy to compare for consistency bugs.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumSectionContribs.cpp`
Purpose: wraps `IDiaEnumSectionContribs` as `IPDBEnumSectionContribs`, preserving the owning `DIASession` because children need it. Key symbols: constructor stores `Session`, enumerator methods create `DIASectionContrib`. Integration role: surfaced by `DIASession::getSectionContribs()`. Study note: session threading matters because section contributions can materialize symbols/compilands later.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumSourceFiles.cpp`
Purpose: wraps `IDiaEnumSourceFiles` as `IPDBEnumSourceFiles`. Important symbols: standard enumerator methods creating `DIASourceFile`. Integration role: used in session-wide source-file enumeration and compiland-specific file queries. Study note: behavior is simple; filtering semantics come from the DIA query that produced the enumerator.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumSymbols.cpp`
Purpose: wraps `IDiaEnumSymbols` and converts each `IDiaSymbol` into a typed `PDBSymbol` via `DIARawSymbol` and `PDBSymbol::create`. Integration role: this is the bridge from untyped COM symbols to LLVM’s class hierarchy. Risk/study note: construction is dynamic and type-driven, so symbol-tag mismatches or incomplete `PDBSymbol::create` coverage show up here as runtime shape issues rather than compile-time errors.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumTables.cpp`
Purpose: wraps `IDiaEnumTables` as `IPDBEnumTables`. Important detail: `Item` lookup uses a `VARIANT` with `VT_UINT`, unlike some other DIA enumerators. Integration role: enables later discovery of specialized DIA table enumerators in `DIASession`. Study note: small but ABI-sensitive because COM method signatures must match exactly.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAError.cpp`
Purpose: defines DIA-specific legacy error-category messages and anchors `DIAError`. Important symbols: `DIAErrorCategory`, `DIAErrCategory()`, `DIAError::ID`. Integration role: used by `DIASession` error translation from HRESULTs. Study note: message set documents the expected operational failure modes for DIA loading and PDB/EXE matching.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAFrameData.cpp`
Purpose: wraps `IDiaFrameData` properties for `IPDBFrameData`. Key symbols: local `PrivateGetDIAValue` template plus getters for address, RVA/VA, length, and program text. Integration role: consumed from frame-data enumerators. Study note: template helper centralizes default-on-failure behavior; that pattern is reused heavily in DIA wrappers.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAInjectedSource.cpp`
Purpose: wraps `IDiaInjectedSource`, exposing metadata and embedded source bytes. Key symbols: getters for CRC, byte size, filenames, compression, and `getCode()` buffer extraction. Dependencies/integration: uses `invokeBstrMethod`, COM byte-buffer APIs, and returns plain strings/integers to LLVM interfaces. Risk/study note: `getCode()` assumes returned byte payload is directly representable as a `std::string`, so binary/non-text injected payloads would be lossy at the API level.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIALineNumber.cpp`
Purpose: wraps `IDiaLineNumber` fields for `IPDBLineNumber`. Key symbols: getters for line/column ranges, section/offset, RVA/VA, length, file/compiland IDs, and statement flag. Integration role: used by session and symbol line queries. Study note: all failures collapse to zero/false, so callers cannot distinguish “missing field” from actual zero-valued debug data.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIARawSymbol.cpp`
Purpose: the main DIA-backed raw-symbol adapter, plus symbol dumping and many typed property accessors. Important symbols: `VariantFromVARIANT`, `PrivateGetDIAValue` overloads, dump macros, child-search methods (`findChildren*`, `findInlineFrames*`, `findInlineeLines*`), and the large accessor surface mapping `IDiaSymbol` to LLVM enums/types. Dependencies/integration: depends on DIA COM, CodeView GUID/symbol formatting, UTF conversion, `PDBSymbol::create`, line/symbol enumerators, and higher-level typed symbol wrappers. Risks/study notes: extremely broad API surface means drift with DIA SDK changes is easy; `VariantFromVARIANT` allocates C strings manually for `VT_BSTR`, so ownership conventions matter; this file is the best study target for understanding what LLVM exposes from DIA and which fields are normalized into PDB enums.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIASectionContrib.cpp`
Purpose: wraps `IDiaSectionContrib` and optionally materializes its owning compiland as a `PDBSymbolCompiland`. Key symbols: `getCompiland`, local `PrivateGetDIAValue`, and property getters for addressing, length, flags, CRCs, and compiland ID. Integration role: returned through `DIAEnumSectionContribs`. Study note: like other wrappers, error handling is lossy and defaulting; consumers should not over-interpret zero values.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIASession.cpp`
Purpose: top-level DIA-backed `IPDBSession` implementation for loading PDB/EXE files and servicing symbol, source, line, table, and debug-stream queries. Important symbols: `ErrorFromHResult`, `LoadDIA`, `createFromPdb`, `createFromExe`, `findSymbolBy*`, `findLineNumbers*`, `findSourceFiles`, `get*` enumerator factories, and `getTableEnumerator`. Dependencies/integration: COM activation, optional no-reg DLL loading for MSVC, UTF-8/UTF-16 path conversion, DIA interfaces, and the full family of DIA wrapper classes. Risks/study notes: assumes COM initialization happened externally; address lookups fall back from VA to RVA using session load address; this is the operational entry point for the DIA backend and where HRESULT-to-LLVM error semantics are defined.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIASourceFile.cpp`
Purpose: wraps `IDiaSourceFile` as `IPDBSourceFile`. Key symbols: file name, unique ID, checksum retrieval/type, and `getCompilands()` which wraps a DIA symbol enumerator in `ConcreteSymbolEnumerator<PDBSymbolCompiland>`. Integration role: used by `DIASession` source-file queries and later pretty-printing via `IPDBSourceFile`. Study note: checksum bytes are returned as raw string data, not hex-encoded; presentation is handled elsewhere.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIATable.cpp`
Purpose: wraps `IDiaTable` metadata and classifies known DIA table names into `PDB_TableType`. Key symbols: `getItemCount`, `getName`, `getTableType`, and name comparisons against `DiaTable_*` constants. Integration role: supports generic table browsing in the DIA backend. Study note: classification is string-based, so unrecognized/new table names degrade to `TableInvalid`.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/GenericError.cpp`
Purpose: defines generic PDB legacy error-category messages and anchors `PDBError`. Important symbols: `PDBErrorCategory`, `PDBErrCategory()`, `PDBError::ID`. Integration role: shared diagnostics for PDB-layer errors that are not DIA- or MSF-specific, including invalid UTF-8 paths and missing DIA support. Study note: these messages are the public contract for several `DIASession` and generic PDB error paths.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/IPDBSourceFile.cpp`
Purpose: provides the base-interface destructor and common `dump()` formatting for PDB source files. Important symbols: `IPDBSourceFile::~IPDBSourceFile`, `IPDBSourceFile::dump`. Integration role: normalizes presentation of source-file checksum metadata across DIA/native backends. Study note: dump output hex-encodes raw checksum bytes and clearly distinguishes `PDB_Checksum::None`.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiModuleDescriptor.cpp`
Purpose: parses one DBI module-info record from a binary stream and exposes its header fields, names, and derived properties. Key symbols: `initialize`, `hasECInfo`, `getTypeServerIndex`, getters over `ModuleInfoHeader`, and `getRecordLength` with 4-byte alignment. Dependencies/integration: uses `BinaryStreamReader`, `RawTypes.h`, and is later aggregated by `DbiModuleList`. Study note: record length is reconstructed from parsed strings rather than stored directly, which is important when iterating variable-length MODI records.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.cpp`
Purpose: builds one MODI record and its associated module symbol stream for PDB emission. Important symbols: symbol accumulation APIs, C13 subsection accumulation, `finalize`, `finalizeMsfLayout`, `commit`, and `commitSymbolStream`; `calculateDiSymbolStreamSize` defines emitted symbol-stream framing. Dependencies/integration: uses `MSFBuilder`, `WritableMappedBlockStream`, CodeView symbol/debug-subsection builders, and string-table fixups. Risks/study notes: relies on 4-byte PDB symbol alignment and a caller-supplied merge callback for unmerged symbols; global-refs substream is explicitly stubbed as zero, so feature completeness is intentionally partial.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiModuleList.cpp`
Purpose: parses DBI module/file-info substreams and offers module descriptors plus per-module source-file iteration. Important symbols: `DbiModuleSourceFilesIterator`, `initializeModInfo`, `initializeFileInfo`, `getModuleDescriptor`, `source_files`, `getFileName`. Dependencies/integration: consumes `DbiModuleDescriptor`, `BinaryStreamReader`, `RawError`, and DBI file-info layout arrays (`ModFileCountArray`, `FileNameOffsets`, `NamesBuffer`). Risks/study notes: contains a workaround for upstream issue 55214 by returning 0 modules when `FileInfoHeader` is absent; iterator compatibility/end semantics are subtle and worth studying before modifying iteration behavior.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStream.cpp`
Purpose: reads and validates DBI stream 3, splits it into substreams, initializes module lists, section contributions/maps, section headers, and old/new FPO data. Important symbols: `reload`, `initializeSectionContributionData`, `initializeSectionHeadersData`, `initializeOldFpoRecords`, `initializeNewFpoRecords`, `createIndexedStreamForHeaderType`, and getters over header fields/substreams. Dependencies/integration: depends on `PDBFile`, `MappedBlockStream`, `DbiModuleList`, `DbgHeaderType`, COFF structures, `DebugFrameDataSubsectionRef`, and raw DBI constants. Risks/study notes: this file enforces strong structural invariants on DBI lengths/alignment and only supports certain section-contribution versions; it is the main native-reader entry point for DBI semantics.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/DbiStreamBuilder.cpp`
Purpose: constructs and serializes a DBI stream, including header, MODI records, file-info, section contributions/map, EC names, and optional debug substreams. Important symbols: setters for DBI header fields, `addModuleInfo`, `addModuleSourceFile`, `generateFileInfoSubstream`, `finalize`, `finalizeMsfLayout`, `createSectionMap`, and `commit`. Dependencies/integration: uses `MSFBuilder`, `DbiModuleDescriptorBuilder`, COFF section flags, `WritableMappedBlockStream`, `ECNamesBuilder`, and parallel symbol-stream commits. Risks/study notes: file-info serialization is layout-sensitive and stores source-file offsets by writing the names buffer first; section map generation is based on inferred reverse-engineered behavior, explicitly noting unknown fields.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/EnumTables.cpp`
Purpose: publishes enum-name tables for PDB section-map descriptor flags. Important symbols: `OMFSegMapDescFlagNames` and `getOMFSegMapDescFlagNames()`. Integration role: supports pretty-printers and diagnostics using `ScopedPrinter`-style enum rendering. Study note: very small file, but changes affect human-readable dumps and tests that compare them.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/FormatUtil.cpp`
Purpose: shared string-formatting helpers for PDB/native pretty-printing. Important symbols: `typesetItemList`, `typesetStringList`, `formatChunkKind`, `formatSymbolKind`, `formatTypeLeafKind`, `formatSegmentOffset`, `formatSectionCharacteristics`. Dependencies/integration: relies on CodeView enums, COFF section flags, and formatting adapters/macros like `RETURN_CASE`/`PUSH_FLAG`. Study note: friendly-vs-raw formatting paths are embedded here, so output-stability tests likely depend on these exact strings.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GSIStreamBuilder.cpp`
Purpose: builds global/public symbol index streams and the shared symbol-record stream for native PDB writing. Important symbols: `GSIHashStreamBuilder`, `BulkPublic` serialization, bucket finalization, `addPublicSymbols`, `addGlobalSymbol`, `finalizeMsfLayout`, `commit*Stream` methods, and `computeAddrMap`. Dependencies/integration: uses CodeView symbol serialization/name extraction, MSF stream allocation, PDB hash algorithms, parallel sort/hash assignment, and on-disk GSI structures. Risks/study notes: record ordering and bucket sorting intentionally mirror Microsoft PDB behavior, including case-insensitive ASCII comparison and stable tie-breaking by symbol offset; duplicate suppression is limited to some symbol kinds (`S_UDT`, `S_CONSTANT`).

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GlobalsStream.cpp`
Purpose: reads the native globals/public hash-table stream and supports name-based lookup into a `SymbolStream`. Important symbols: `GlobalsStream::reload`, `findRecordsByName`, `GSIHashTable::read`, and helper readers for GSI header/records/buckets. Dependencies/integration: depends on MSF mapped streams, `SymbolStream`, PDB hash functions, and raw GSI record layouts. Risks/study notes: compressed-bucket decoding and the hardcoded `12`-byte inflated-record stride are format assumptions taken from reference behavior; name lookup is exact string match after bucket selection.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/Hash.cpp`
Purpose: implements legacy PDB hash functions used across name tables, TPI/IPI, and buffer checksums. Important symbols: `hashStringV1`, `hashStringV2`, `hashBufferV8`. Dependencies/integration: uses endian helpers and `JamCRC`; these hashes feed GSI/global lookup and other native PDB structures. Risks/study notes: functions reinterpret raw string bytes as little-endian integers, so exact byte layout is the ABI; any change here is format-breaking.

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/HashTable.cpp`
Purpose: serializes/deserializes sparse bit vectors used by native PDB hash-table structures. Important symbols: `readSparseBitVector` and `writeSparseBitVector`. Dependencies/integration: uses `BinaryStreamReader`/`Writer`, `SparseBitVector<>`, and `RawError` diagnostics. Study note: write side computes required words from `find_last() + 1`, so empty-vector behavior and bounds assumptions are worth checking in callers.
