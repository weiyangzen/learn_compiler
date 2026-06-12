# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8210303ccd49_0001: lines 1-6451
- chunk_7708e7ca590b_0002: lines 6452-6903

## Synthesized Findings

### chunk_8210303ccd49_0001 lines 1-6451

# Chunk Research: chunk_8210303ccd49_0001

Source path: `sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.cpp`
Line range: 1-6451

## Scope

This chunk covers the beginning of LLDB's Mach-O object-file plugin implementation through the first half of `ObjectFileMachO::SaveCore`. It includes plugin registration, Mach-O header parsing, section creation, symbol-table parsing and synthesis, architecture/UUID/version/dependency discovery, corefile metadata readers, load-address mapping, and the start of Mach-O corefile writing.

The chunk ends in the middle of `SaveCore`, immediately after dispatching LC_THREAD register serialization for ARM64, ARM, and x86_64 and just before handling the RISC-V case.

## Public and Internal APIs Defined

- `ObjectFileMachO::Initialize`, `Terminate`, `CreateInstance`, `CreateMemoryInstance`, and `GetModuleSpecifications` implement plugin lifecycle and object creation for file-backed and memory-backed Mach-O images.
- Segment/section-name helpers return canonical `ConstString`s for `__TEXT`, `__DATA`, `__DATA_DIRTY`, `__DATA_CONST`, `__OBJC`, `__LINKEDIT`, `__DWARF`, `__LLVM_COV`, `__eh_frame`, and `__lldb_no_nlist`.
- `MagicBytesMatch`, static `ParseHeader`, instance `ParseHeader`, `GetByteOrder`, `GetAddressByteSize`, `IsExecutable`, `IsDynamicLoader`, `IsSharedCacheBinary`, and `IsKext` implement basic Mach-O identity and header decoding.
- `GetAddressClass`, `IsStripped`, `GetEncryptedFileRanges`, `CreateSections`, `ProcessSegmentCommand`, `ProcessDysymtabCommand`, and `ParseSymtab` build LLDB sections and symbols from load commands, nlists, dyld tries, indirect symbols, function starts, and optional eh-frame information.
- `Dump`, `GetUUID`, `GetAllArchSpecs`, static/instance `GetArchitecture`, `GetVersion`, `GetMinimumOSVersion`, `GetSDKVersion`, and `GetDependentModules` expose object metadata to LLDB.
- `GetEntryPointAddress`, `GetBaseAddress`, `GetNumThreadContexts`, `FindLC_NOTEByName`, `GetIdentifierString`, `GetAddressableBits`, `GetCorefileMainBinaryInfo`, `GetCorefileThreadExtraInfos`, `GetCorefileProcessMetadata`, and `GetThreadContextAtIndex` handle executable entry points and Mach-O corefile metadata.
- `CalculateType`, `CalculateStrata`, `GetProcessSharedCacheUUID`, `GetLLDBSharedCacheUUID`, `GetIsDynamicLinkEditor`, `CanTrustAddressRanges`, `AllowAssemblyEmulationUnwindPlans`, `GetMachHeaderSection`, `IsGOTSection`, `SectionIsLoadable`, `CalculateSectionLoadAddressForMemoryImage`, and `SetLoadAddress` classify object files and map file sections to target load addresses.
- `CreateAllImageInfosPayload` writes the custom `all image infos` LC_NOTE payload used by LLDB Mach-O corefiles.
- `SaveCore` begins Mach-O core creation by validating Apple target triples, selecting core memory ranges, creating segment commands, initializing a Mach-O core header, and preparing per-thread LC_THREAD data.

## Register Context Helpers

Lines 142-749 define a small LC_THREAD serialization/parsing layer for Mach-O core/debug use:

- `PrintRegisterValue` reads a named register from a `RegisterContext`, falls back to an alternate name, writes exactly the requested byte width, and zero-fills missing/unreadable registers.
- `RegisterContextDarwin_x86_64_Mach`, `RegisterContextDarwin_arm_Mach`, `RegisterContextDarwin_arm64_Mach`, and `RegisterContextDarwin_riscv32_Mach` subclass Darwin register contexts and load register state from LC_THREAD payloads.
- Each class overrides backend read/write hooks to avoid live kernel/thread I/O; register data is treated as already materialized from the Mach-O command.
- Each class has `Create_LC_THREAD(Thread *, Stream &)`, used later by `SaveCore`, to serialize live thread registers into LC_THREAD payload bytes.

State handled here includes GPR, FPU, exception, debug, and CSR register sets depending on architecture. Some FPU support is partial or omitted, especially x86_64 FPU serialization, which is commented out.

## Header, Plugin, and Object Creation Control Flow

`Initialize` registers this plugin with `PluginManager` using file instance creation, memory instance creation, module-spec discovery, and core saving callbacks. `Terminate` unregisters the file creation callback.

File object creation works as follows:

1. `CreateInstance` maps file data if the caller did not provide an extractor.
2. It rejects non-Mach-O magic or `MH_FILESET` files.
3. It remaps the whole requested object if the extractor only contained a prefix.
4. It constructs `ObjectFileMachO`, calls `ParseHeader`, and returns the object only on success.

Memory object creation mirrors this flow with `WritableDataBufferSP` and a process/header address. Both constructors initialize Mach-O section state, entry-point cache, thread-context cache flags, reexported dylibs, assembly-emulation unwind permission, and zeroed header/dysymtab storage.

`ParseHeader` sets byte order and address byte size based on magic (`MH_MAGIC`, `MH_MAGIC_64`, `MH_CIGAM`, `MH_CIGAM_64`), reads six 32-bit header fields, and skips the 64-bit reserved word when present. The instance form also computes possible architecture specs from load commands, matches the module's requested architecture, calls `SetModulesArchitecture`, and ensures load commands are present by reading from memory or mapping the file as needed.

## Section Construction

`CreateSections` builds `m_sections_up` once. It scans all load commands, delegates `LC_SEGMENT` and `LC_SEGMENT_64` to `ProcessSegmentCommand`, records `LC_DYSYMTAB`, and notifies the owning module if dSYM segment addresses forced section-file-address changes.

Important section helpers:

- `SanitizeSegmentCommand` adjusts shared-cache segment file offsets when parsing local shared-cache images and clamps or clears corrupt segment file ranges that exceed `m_length`.
- `GetSegmentPermissions` maps Mach VM protections to LLDB section permissions.
- `GetSectionType` maps Mach-O section flags and well-known section names to LLDB `SectionType` values, including code, C strings, pointer tables, ObjC metadata, DWARF, EH frame, compact unwind, CTF, Swift AST, LLDB summaries/formatters, and zero-fill.
- `SegmentParsingContext` carries encrypted file ranges, the unified section list, next segment/section IDs, and whether file addresses changed.

`ProcessSegmentCommand` reads a segment, sanitizes it, creates a top-level container `Section`, and then creates child sections for each `section_64`/`section`. It handles several non-trivial cases:

- dSYM files reuse existing unified sections except private `__LINKEDIT`.
- dSYM file addresses can replace object-file section addresses when shared-cache rearrangement makes the dSYM addresses the correct basis for DWARF resolution.
- Unnamed segments are represented by synthetic/fake segment containers derived from child `segname` fields.
- Shared-cache local images rewrite section offsets from VM addresses relative to the cached `__TEXT` base.
- 64-bit Mach-O sections only carry 32-bit file offsets; the code tracks overflow with `section_offset_adjust` for files crossing 4 GB boundaries.
- Segment-level encryption comes from `SG_PROTECTED_VERSION_1`; section-level encryption can also be inferred from `LC_ENCRYPTION_INFO`/`LC_ENCRYPTION_INFO_64` ranges.

## Symbol Table Parsing

`ParseSymtab` is the largest API in this chunk and is highly stateful. It reads load commands for `LC_SYMTAB`, `LC_DYSYMTAB`, dyld info/export trie commands, dylib dependency commands, `LC_FUNCTION_STARTS`, and `LC_UUID`.

Data sources differ by object location:

- For in-memory process images, it derives live `__LINKEDIT` addresses from the target, reads nlists, indirect symbols, string tables, function starts, and dyld data from process memory according to `target.memory-module-load-level`. Dyld itself is forced to complete loading.
- For file-backed objects, it creates subset extractors from `m_data_nsp`.
- For local shared-cache images, it slides linkedit-related file offsets from shared-cache-relative offsets to image-relative offsets.

Symbol synthesis and classification use these sources:

- nlist entries from `LC_SYMTAB`;
- dyld export trie entries parsed recursively by `ParseTrieEntries`;
- function starts from `LC_FUNCTION_STARTS`;
- fallback function starts from `__eh_frame` FDEs for non-dSYM objects;
- indirect symbol tables for stubs/trampolines;
- reexport dylib information and undefined-symbol descriptors;
- iOS-only dyld shared cache local nlist data via dyld SPI and Mach VM reads.

The parser tracks `symbols_added` to avoid duplicate synthetic symbols, maps original nlist indexes to final symbol indexes for later indirect-symbol synthesis, and keeps STABS state stacks/maps for function, source-file, include, brace, common-block, static, and global symbols.

Normal nlist parsing is intentionally two-pass:

1. Parse all nlists into a vector.
2. Process debug/STABS symbols first.
3. Process non-debug symbols second so linker symbols can merge into existing debug symbols.

Types are inferred from nlist type, section type, section ancestry, known ObjC symbol prefixes, import sections, EH frame sections, resolver addresses, and section flags. The code coalesces matching `N_FUN`, `N_STSYM`, and `N_GSYM` symbols to avoid duplicate entries, sets weak/reference flags, synthesizes ObjC demangled names when possible, trims unused symbol slots, then adds synthetic dyld-trie symbols, function-start symbols, indirect trampoline/resolver symbols, and reexported symbols.

## Architecture, UUID, Version, and Dependency Metadata

`GetUUID(header, data, lc_offset)` scans `LC_UUID`, ignores a known repeated OpenCL UUID, and returns an empty UUID on malformed data. Instance `GetUUID` guards with the module mutex.

`GetAllArchSpecs` builds candidate `ModuleSpec`s by combining Mach-O CPU type/subtype with OS information from legacy `LC_VERSION_MIN_*` commands and modern `LC_BUILD_VERSION` commands. It handles preload binaries specially, sets Apple vendor for standalone ARM preload binaries, treats legacy x86 non-macOS version-min binaries as simulators, and includes platform-to-OS/environment mapping for macOS, iOS, tvOS, watchOS, bridgeOS, DriverKit, Mac Catalyst, simulators, and XROS.

`GetDependentModules` scans dylib/rpath load commands, skips delayed-init alternate `LC_LOAD_DYLIB` encodings, records direct absolute dependencies, expands `@rpath`, `@loader_path`, and `@executable_path` where possible, and only resolves `@executable_path` dependencies when the object is itself the executable.

`GetVersion` extracts the current version from `LC_ID_DYLIB`. `FindMinimumVersionInfo`, `GetMinimumOSVersion`, and `GetSDKVersion` decode version-min/build-version payloads, although both minimum OS and SDK accessors currently call the same helper that reads the minimum OS field.

## Corefile and LC_NOTE Readers

Corefile metadata support includes:

- `GetNumThreadContexts`, which caches file ranges for `LC_THREAD` payloads.
- `GetThreadContextAtIndex`, which creates one of the architecture-specific `RegisterContextDarwin_*_Mach` wrappers over the cached LC_THREAD data.
- `FindLC_NOTEByName`, which returns `(payload_offset, payload_size)` tuples for matching LC_NOTE owners.
- `GetIdentifierString`, which prefers the `kern ver str` LC_NOTE version 1 payload and falls back to obsolete `LC_IDENT`.
- `GetAddressableBits`, which reads `addrable bits` LC_NOTE versions 3 and 4.
- `GetCorefileMainBinaryInfo`, which reads `main bin spec` LC_NOTE versions up to 2, yielding a main binary address or slide, UUID, and binary type.
- `GetCorefileThreadExtraInfos`, which validates `process metadata` JSON thread count against LC_THREAD count and extracts per-thread IDs.
- `GetCorefileProcessMetadata`, which reads and parses the first `process metadata` LC_NOTE JSON dictionary.

These readers all rely on load-command payload offsets being valid in `m_data_nsp`; most are guarded by the module mutex and log malformed or unexpected metadata rather than throwing.

## Load Address and Classification Control Flow

`CalculateType` maps Mach-O filetype to LLDB object type. It treats 32-bit `MH_OBJECT` files with UUIDs as possible kext-like shared libraries and sets kernel strata as a side effect.

`CalculateStrata` maps Mach-O filetype and flags to user/kernel/raw/unknown strata. Notable behavior: `MH_EXECUTE` with `MH_DYLDLINK` is user strata; otherwise the presence of a `__KLD` section makes it kernel, else raw image.

`GetEntryPointAddress` caches the entry point. It reads `LC_UNIXTHREAD`/`LC_THREAD` register state for ARM, ARM64, and x86_64 by hard-coded PC/RIP offsets; supports `LC_MAIN` by adding the entry offset to `__TEXT`; falls back to `_dyld_start` for dynamic loaders; and finally tries a `start` code symbol.

`GetMachHeaderSection`, `SectionIsLoadable`, `CalculateSectionLoadAddressForMemoryImage`, and `SetLoadAddress` work together to map Mach-O file sections to a target:

- loadable sections must belong to the same module, not be thread-specific, and must exclude special cases such as firmware `__LLVM_COV`, most file-backed/kernel `__LINKEDIT`, and `__DWARF`;
- the Mach header section is preferably loadable `__TEXT`, otherwise the first loadable top-level section at file offset zero;
- `SetLoadAddress` either adds a slide to every loadable top-level section or computes each load address relative to the Mach header section.

## Corefile Writing Start

The chunk defines POD structs for the `all image infos` LC_NOTE payload:

- `all_image_infos_header`
- `image_entry`
- `segment_vmaddr`

`CreateAllImageInfosPayload` gathers the target image list, optionally reduces stack-only corefiles to modules executing in selected stack frames, records UUIDs of executing modules, computes fixed and variable payload layout, writes image entries, segment-name/load-address arrays, and filepath C strings, and returns the final file offset after the payload.

`SaveCore` begins by asserting a process and output file, defaulting unspecified style to dirty-only, validating Apple OS/vendor and supported CPU families, calling `CalculateCoreFileSaveRanges`, converting memory ranges to Mach-O segment commands, creating the Mach-O core header, and preparing per-thread LC_THREAD payloads. The function is incomplete in this chunk; line 6451 is inside the architecture switch at the `CPU_TYPE_RISCV` case.

## Persistent State Mutated

- `m_header`: parsed Mach-O header, used by almost every API.
- `m_dysymtab`: lazily filled by `IsStripped`, `CreateSections`, or `ParseSymtab`.
- `m_sections_up`: object-local section list built by `CreateSections`.
- `m_mach_sections`: raw Mach-O section records, indexed with a leading `NO_SECT` placeholder, later used for indirect symbol stub synthesis.
- `m_entry_point_address`: cached entry point.
- `m_thread_context_offsets` and `m_thread_context_offsets_valid`: cached LC_THREAD payload ranges.
- `m_reexported_dylibs`: populated while scanning dylib load commands.
- `m_allow_assembly_emulation_unwind_plans`: disabled when user binaries lack function starts/eh-frame function boundary information.
- `m_text_address` and `m_linkedit_original_offset`: shared-cache offset normalization state.
- `m_min_os_version` and `m_sdk_versions`: cached version tuples.

## Key Dependencies

This chunk depends heavily on LLDB core abstractions: `ObjectFile`, `Module`, `ModuleSpec`, `PluginManager`, `Section`, `SectionList`, `Symtab`, `Symbol`, `Address`, `Target`, `Process`, `Thread`, `ThreadList`, `DynamicLoader`, `DataExtractor`, `FileSpec`, `FileSpecList`, `Status`, `UUID`, `StreamString`, `Progress`, `Debugger`, `StructuredData`, and `DWARFCallFrameInfo`.

It also depends on LLVM/Mach-O definitions and helpers: `llvm::MachO` load command constants and structs, CPU/filetype/platform constants, `llvm::Triple`, `llvm::VersionTuple`, `llvm::StringRef`, `llvm::SmallString`, `llvm::DenseMap`, `llvm::DenseSet`, `llvm::scope_exit`, and `formatv`.

Apple-only paths depend on dyld SPI, Mach VM APIs, `dlsym`, `uuid_t`, `vm_read`, `vm_region_64`, `vm_deallocate`, `dyld_for_each_installed_shared_cache`, `dyld_shared_cache_*`, and `dyld_image_local_nlist_content_4Symbolication`.

## Risks and Edge Cases

- Many load-command loops trust `cmdsize` for advancement after partially failed reads; malformed `cmdsize` values can cause missed parsing or bad offsets, although most reads are guarded.
- `SanitizeSegmentCommand` reports warnings but cannot propagate errors, so corrupt/truncated segment data is represented by cleared or truncated sections.
- Shared-cache local image handling mutates symbol/linkedit offsets and segment file offsets; incorrect `m_text_address` or `m_linkedit_original_offset` propagation would affect sections and symbols across the object.
- `ParseSymtab` is highly entangled. Symbol array resizing invalidates raw `Symbol *` pointers, so the code explicitly nulls some pointers after resize; other future edits must maintain that discipline.
- The iOS shared-cache local symbol path uses platform-specific block syntax and Mach VM copies, making behavior conditional on target/platform availability and SPI stability.
- `ParseTrieEntries` is recursive and does not appear to track visited trie offsets; corrupt tries with cycles could risk excessive recursion.
- `GetCorefileProcessMetadata` trims trailing NUL bytes with `while (buf.back() == '\0')`; an empty payload would make `back()` unsafe.
- `GetMinimumOSVersion` and `GetSDKVersion` both call `FindMinimumVersionInfo`, which reads minimum OS fields; SDK extraction may be incomplete or intentionally unresolved elsewhere.
- LC_THREAD parsing/serialization support is uneven across architectures and register classes; x86_64 FPU serialization is commented out, and the SaveCore RISC-V branch lies beyond this chunk.
- `GetEntryPointAddress` uses hard-coded register-state offsets for thread commands, which are brittle across ABI changes or unsupported CPU types.
- `GetDependentModules` resolves `@loader_path` and `@executable_path` rpaths using this object's directory; this is pragmatic but may not match all dyld runtime resolution contexts.

## Unresolved Cross-Chunk References

- `ObjectFileMachO::SaveCore` continues past line 6451. The remaining RISC-V LC_THREAD handling, load-command sizing, LC_NOTE emission, memory writing, file I/O, error handling, and final return behavior are outside this chunk.
- `ObjectFileMachO::GetCorefileAllImageInfos` and `ObjectFileMachO::LoadCoreFileImages` are declared later in this source file and are not covered here, although this chunk defines the `all image infos` payload format they likely consume.
- Header declarations and member definitions in `ObjectFileMachO.h` are outside this chunk; inferred member state should be checked there for exact types and invariants.
- Helper types such as `LinkeditDataCommandLargeOffsets`, `DyldInfoCommandLargeOffsets`, `DysymtabCommandLargeOffsets`, `SymtabCommandLargeOffsets`, `EncryptedFileRanges`, and `FileRangeArray` are used here but defined elsewhere.
- Base-class behavior for `ObjectFile::GetSectionList`, `GetSymtab`, `SetModulesArchitecture`, `ReadMemory`, `MapFileData`, `CalculateType`, `CalculateStrata`, and `SaveCoreOptions` is outside this chunk.
- Architecture-specific Darwin register-context base classes determine register layouts, flavor constants, and word counts consumed by the LC_THREAD wrappers but are defined in other files.


### chunk_7708e7ca590b_0002 lines 6452-6903

# Chunk Research: chunk_7708e7ca590b_0002

Source path: `sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.cpp`
Line range: 6452-6903

## Scope

This chunk covers the tail of `ObjectFileMachO::SaveCore`, all of
`ObjectFileMachO::GetCorefileAllImageInfos`, and all of
`ObjectFileMachO::LoadCoreFileImages`. It bridges two related responsibilities:
writing LLDB-produced Mach-O core files with LC_THREAD, LC_SEGMENT, and LC_NOTE
metadata, then reading Mach-O core-file LC_NOTE metadata to reconstruct the
target's loaded images.

## APIs And Entry Points

- `ObjectFileMachO::SaveCore(const lldb::ProcessSP &process_sp,
  SaveCoreOptions &options, Status &error)` is already in progress when this
  chunk starts. The visible portion finalizes core-file layout, writes the
  Mach-O header/load commands/LC_NOTE payloads, and streams inferior memory into
  segment file ranges.
- `ObjectFileMachO::GetCorefileAllImageInfos()` returns a
  `MachOCorefileAllImageInfos` value populated from LC_NOTE payloads named
  `"all image infos"` and `"load binary"`.
- `ObjectFileMachO::LoadCoreFileImages(lldb_private::Process &process)`
  consumes `GetCorefileAllImageInfos()`, asks platform plugins and the dynamic
  loader to materialize modules, sets load addresses or per-section load
  addresses, notifies the target, and flushes the process.

## SaveCore Control Flow

- The chunk begins inside the per-thread architecture switch, completing the
  RISC-V LC_THREAD writer path with
  `RegisterContextDarwin_riscv32_Mach::Create_LC_THREAD`.
- `mach_header.sizeofcmds` is derived from the number of memory segment load
  commands and the 32-bit versus 64-bit Mach-O command size. Each LC_THREAD and
  LC_NOTE increments `mach_header.ncmds` and contributes to `sizeofcmds`.
- Optional `"addrable bits"` LC_NOTE emission is controlled by
  `process_sp->GetCodeAddressMask() != LLDB_INVALID_ADDRESS_MASK`. The payload
  stores version `4`, the count of address bits inferred from `~address_mask`,
  the same low/high address-bit count, and a reserved field.
- `"process metadata"` LC_NOTE is always emitted. Its payload is compact
  `StructuredData::Dictionary` JSON-like data containing a `threads` array with
  each core-file thread's `thread_id`, using
  `process_sp->CalculateCoreFileThreadList(options)`.
- `"all image infos"` LC_NOTE is always emitted. Its payload is produced by the
  earlier helper `CreateAllImageInfosPayload(process_sp, file_offset, payload,
  options)`, which also returns the next file offset after the payload.
- LC_NOTE load commands are serialized into the load-command buffer with
  `LC_NOTE`, `sizeof(note_command)`, a fixed 16-byte owner/name field,
  `payload_file_offset`, and payload size. The code intentionally uses
  `strncpy` into a 16-byte field because Mach-O LC_NOTE owner names are fixed
  width and not guaranteed to be NUL-terminated.
- Segment file offsets are assigned only after LC_NOTE payload layout is known;
  the next segment data is aligned to a 4096-byte page boundary and each
  segment's `fileoff` advances by `segment.filesize`.
- LC_THREAD commands are written after LC_NOTE commands and before LC_SEGMENT
  commands. Their payload streams were built earlier and this chunk prepends
  command and command-size fields.
- Each segment load command is serialized as LC_SEGMENT_64 or LC_SEGMENT based
  on `addr_byte_size`, with 64-bit fields truncated to 32-bit only in the 32-bit
  output case.
- The output file is opened write-only, truncating or creating as needed through
  `FileSystem::Instance().Open`. On success, the buffered Mach-O header and load
  commands are written first.
- LC_NOTE payloads are written by seeking to each note's `payload_file_offset`
  and writing its `StreamString` data. A seek failure creates a formatted
  `Status` and returns `false` immediately from `SaveCore`.
- Memory segment contents are written by seeking to each segment's `fileoff`,
  reporting progress to the debugger's async output stream, reading one 0x1000
  byte page at a time via `process_sp->ReadMemoryFromInferior`, and writing the
  page to the core file.
- If a memory page cannot be read in full, the code writes zero bytes for that
  page-sized range and continues. This preserves segment size/layout even when
  some inferior pages are unreadable.

## Core-File Image Parsing Control Flow

- `GetCorefileAllImageInfos()` creates an empty return object and enables
  object/symbol/process/dynamic-loader logging.
- It first calls `FindLC_NOTEByName("all image infos")`. For every matching
  note, it reads a payload header from `m_data_nsp`: version, image count, and
  the file offset of the image-entry array.
- Version mismatch is terminal for this method: if any `"all image infos"` note
  has a version other than `1`, the method returns the image list accumulated so
  far, which is usually empty for the first note.
- For each image entry, the method reads filepath offset, UUID bytes, load
  address, segment-address table offset, segment count, and a
  `currently_executing` flag. It then resolves the file path with `GetCStr`,
  wraps the UUID bytes in `UUID`, and records the load address and execution
  flag.
- For each segment-address record, it reads a 16-byte segment name, forces a
  local NUL terminator in `segname[16]`, reads the segment VM address, skips an
  unused 8-byte field, and appends `(ConstString(segname), vmaddr)` to the
  image entry.
- The method then handles older or alternate LC_NOTE payloads named
  `"load binary"`. Version `1` payloads provide UUID, load address, slide, and
  filename directly. These entries are marked `currently_executing = true` and
  appended without per-segment load addresses.

## LoadCoreFileImages Control Flow

- `LoadCoreFileImages` gets all parsed image metadata, initializes a log,
  creates a `ModuleList added_modules`, and iterates every
  `MachOCorefileImageEntry`.
- It first asks each configured platform plugin whether the image at
  `image.load_address` is a platform binary by calling
  `LoadPlatformBinaryAndSetup(&process, image.load_address, true)`. If handled,
  it logs and skips the rest of the image.
- Otherwise, it decides whether the numeric value is an absolute load address or
  a slide/offset. `value_is_offset` is true only when `image.load_address` is
  `LLDB_INVALID_ADDRESS`; in that case `image.slide` is used, with a fallback to
  zero when both address and slide are invalid.
- If the image has a valid UUID, or has a usable absolute load address,
  `DynamicLoader::LoadBinaryWithUUIDAndAddress` is called. The call requests no
  immediate target notification, uses `set_load_address` only when the image has
  no explicit segment-address list, and allows memory-image last-resort loading
  when segment load addresses are available.
- When a module is returned, it is appended to `added_modules` without
  notification. If the image has per-segment addresses, the code finds matching
  sections by segment name in the module object's `SectionList` and calls
  `Target::SetSectionLoadAddress` for each found section.
- Images without per-segment addresses use `Module::SetLoadAddress` with either
  slide/offset or absolute load address semantics.
- After all images are processed, any added modules trigger
  `Target::ModulesDidLoad(added_modules)`, `process.Flush()`, and `true`. If no
  module was added, the method intends to return `true` when only a platform
  binary was found, otherwise returns `false`.

## State And Data

- `SaveCore` mutates local layout state: `mach_header.ncmds`,
  `mach_header.sizeofcmds`, `file_offset`, the `lc_notes` vector, each
  `segment.fileoff`, and the output `Status error`.
- `LCNoteEntry` stores the LC_NOTE owner name, payload file offset, and binary
  payload stream. This chunk creates entries for `"addrable bits"`, `"process
  metadata"`, and `"all image infos"`.
- `GetCorefileAllImageInfos` reads object-file bytes through `m_data_nsp` and
  writes only local return state in `MachOCorefileAllImageInfos`.
- `MachOCorefileImageEntry` carries filename, UUID, load address, slide,
  execution marker, and optional segment load addresses.
- `LoadCoreFileImages` mutates the live debugging target by adding modules,
  setting section or module load addresses, notifying `ModulesDidLoad`, and
  flushing the process.

## Dependencies

- LLVM Mach-O constants and structures: `LC_THREAD`, `LC_NOTE`,
  `segment_command`, `segment_command_64`, `note_command`, Mach-O CPU types, and
  Mach-O header fields.
- LLDB process and target APIs: `Process::GetCodeAddressMask`,
  `Process::CalculateCoreFileThreadList`, `Process::ReadMemoryFromInferior`,
  `Target::GetImages`, `Target::SetSectionLoadAddress`,
  `Target::ModulesDidLoad`, and `Process::Flush`.
- LLDB file and stream APIs: `FileSystem::Open`, `File::Write`,
  `File::SeekFromStart`, `StreamString`, `StructuredData`, and `Status`.
- Register-context writers for LC_THREAD payloads, including the RISC-V path
  visible at the chunk boundary and the ARM/x86 paths immediately before it.
- The earlier static `CreateAllImageInfosPayload` helper defines the binary
  payload layout that `GetCorefileAllImageInfos` reads back.
- The earlier `FindLC_NOTEByName` helper locates LC_NOTE payload offset and size
  pairs in this object's Mach-O load commands.
- Dynamic loading/platform APIs:
  `PlatformList::LoadPlatformBinaryAndSetup` and
  `DynamicLoader::LoadBinaryWithUUIDAndAddress`.

## Risks And Edge Cases

- `LoadCoreFileImages` declares `found_platform_binary` and later uses it to
  return `true` for the platform-only case, but the visible platform-handled
  branch logs and `continue`s without setting it. As written in this chunk, a
  core where every discovered binary is handled by the platform plugin can fall
  through to `false` despite the comment at lines 6896-6899.
- `GetCorefileAllImageInfos` ignores the LC_NOTE payload size returned by
  `FindLC_NOTEByName`. The parser trusts offsets and counts from the payload,
  so malformed or truncated core notes depend on `DataExtractor` behavior
  rather than explicit bounds checks in this method.
- A non-version-1 `"all image infos"` note returns immediately and prevents
  subsequent `"all image infos"` notes or `"load binary"` notes from being
  considered. That makes mixed-version or duplicate-note recovery fragile.
- Segment names are fixed-width 16-byte Mach-O names. The writer deliberately
  permits non-NUL-terminated names; the reader copies 16 bytes and appends a
  local terminator. This is correct for the format but sensitive to any future
  layout change in the producer helper.
- In `SaveCore`, unreadable inferior pages are silently zero-filled. This is
  useful for producing a complete core layout but may hide read failures unless
  callers inspect logging or compare the core against expected memory.
- `SaveCore` reports memory-region progress with `segment.vmsize` while writing
  `segment.filesize`; they are set equal in the preceding chunk. Future changes
  that decouple those fields would need to revisit this assumption.
- 32-bit core output casts segment VM/file fields to `uint32_t`. The earlier
  architecture and range calculations must guarantee representable values.
- `LoadCoreFileImages` assumes `module_sp->GetObjectFile()` is non-null before
  calling `GetSectionList()` in the per-segment load-address path.

## Unresolved Cross-Chunk References

- The start of `SaveCore` is outside this chunk. It defines supported platform
  and architecture gating, `segment_load_commands`, the initial Mach-O header,
  and most LC_THREAD architecture cases.
- The structures `all_image_infos_header`, `image_entry`, and
  `segment_vmaddr`, plus `CreateAllImageInfosPayload`, are defined earlier and
  determine the exact payload ABI consumed here.
- `FindLC_NOTEByName` is defined earlier and determines how LC_NOTE owner names
  are matched, how payload offsets are obtained, and whether note payload sizes
  are validated.
- The class declarations for `MachOCorefileImageEntry`, `LCNoteEntry`, and
  `MachOCorefileAllImageInfos` are in `ObjectFileMachO.h`.
- The caller contract for `SaveCore` return values versus `Status error` is not
  visible here. This chunk returns `true` after claiming Mach-O core handling
  even when `error` may describe an output failure, except for specific LC_NOTE
  payload seek/write early returns.

