# Research: sources/llvm-project/lldb/include/lldb/Symbol/ObjectFile.h

## Purpose
`ObjectFile.h` defines LLDB's object-file plugin interface. Implementations parse executable, shared library, core, debug-info, archive member, JIT, and in-memory object formats, exposing architecture, sections, symbols, UUIDs, byte order, loadable data, and unwind information to the rest of LLDB.

## Important APIs and Data Structures
`lldb_private::ObjectFile` inherits `std::enable_shared_from_this`, `PluginInterface`, and `ModuleChild`. Important enums are `Type`, `Strata`, and `BinaryType`, which classify object role, debugging domain, and corefile binary hints. `LoadableData` describes bytes to load into a target.

Core APIs include static plugin selection (`FindPlugin`, `GetModuleSpecifications`, `IsObjectFile`), archive path splitting, required virtual format hooks (`Dump`, `GetAddressByteSize`, `GetDependentModules`, `IsExecutable`, `GetArchitecture`, `CreateSections`, `ParseSymtab`, `IsStripped`, `GetUUID`, `GetByteOrder`, `ParseHeader`, `CalculateType`, `CalculateStrata`), and lazily managed accessors for sections and `Symtab`. Optional hooks cover entry/base/image-info addresses, corefile thread/process metadata, register contexts, version information, dynamic linker identification, section reads with decompression, loadable bare-metal data, call-frame info, GOT recognition, and corefile image loading.

Protected state includes file identity, cached type/strata, file offset/length, `DataExtractor`, weak process pointer for in-memory objects, section and symtab caches, a `once_flag` for symbol parsing, and an optional cache hash.

## Control Flow
Module loading asks `FindPlugin` to try registered object-file plugins against initial bytes or process memory. A selected plugin parses enough header state to report architecture/type/strata and then lazily creates sections and symbols on demand. `GetSectionList` delegates to `CreateSections`; `GetSymtab` coordinates locking, one-time parsing, finalization, and cache behavior before returning a populated symbol table. Type and strata are calculated lazily the first time `GetType` or `GetStrata` is called.

For core files and in-memory object files, optional methods provide metadata, thread register contexts, binary location hints, process notes, and image-loading behavior. Section data reads centralize raw extraction and transparent decompression.

## Dependencies
The header depends on module/plugin infrastructure, `Symtab`, `UnwindTable`, data extraction, file specs, structured data, UUIDs, LLVM threading and version utilities, and many LLDB forward-declared target/process/register/section classes. It also declares LLVM `format_provider` specializations and JSON conversion for `ObjectFile::Type`.

## Integration Points
`ObjectFile` is the foundation for `Module`, `SectionList`, `Symtab`, `SymbolVendor`, `SymbolFile`, `UnwindTable`, dynamic loader selection, corefile loading, and target memory loading. It is also the format boundary where plugin-specific binary parsing becomes LLDB's normalized address, section, symbol, UUID, and metadata model.

## Risks
This interface is broad and concurrency-sensitive. Lazy `Symtab` creation must avoid module-lock deadlocks and must remain valid after `ClearSymtab`. Incorrect `CalculateType`, `CalculateStrata`, or architecture reporting can select the wrong debugger plugins. Raw versus decompressed section reads have distinct APIs; using the wrong one can corrupt debug-info consumers. In-memory objects rely on weak process lifetime. Corefile metadata methods have many optional defaults, so missing overrides can silently degrade debugging.

## Test/Build Signals
Build signals include all object-file plugins satisfying pure virtual methods and maintaining LLVM RTTI/format/json declarations. Tests should cover plugin probing, section and symtab lazy creation, cache hash stability, archive path splitting, compressed section reads, corefile metadata extraction, in-memory object parsing, load address setting, and symbol type inference from names.
