# Research: sources/llvm-project/lldb/source/Expression/ObjectFileJIT.cpp

## Purpose

`ObjectFileJIT.cpp` implements LLDB's `ObjectFile` plugin wrapper for JIT-generated code and data. Unlike normal object files, it is backed by an `ObjectFileJITDelegate` rather than disk or process memory headers.

## Important APIs and Data Structures

- `ObjectFileJIT::Initialize()` and `Terminate()` register and unregister the plugin.
- `CreateInstance()`, `CreateMemoryInstance()`, and `GetModuleSpecifications()` deliberately return no file-backed or memory-backed instances.
- Delegate-driven methods include `ParseSymtab()`, `CreateSections()`, and `GetArchitecture()`.
- Object metadata overrides include `CalculateType()`, `CalculateStrata()`, `GetByteOrder()`, `GetAddressByteSize()`, `SetLoadAddress()`, and `ReadSectionData()`.

## Control Flow

Construction stores a weak delegate reference and initializes the `DataExtractor` byte order and address size from that delegate. Section and symbol population are lazy: `ParseSymtab()` asks the delegate to populate the symbol table, and `CreateSections()` asks it to populate a private `SectionList` and copies that into the unified section list. `SetLoadAddress()` iterates non-empty, non-thread-specific sections and registers their load addresses in the target by adding the requested offset. Section reads treat section file offsets as in-memory pointers supplied by the delegate.

## Dependencies

The file depends on `PluginManager`, `ObjectFile`, `Module`, `SectionList`, `Symtab`, `Target`, `SectionLoadList`, `DataBufferHeap`, `ArchSpec`, `UUID`, `Timer`, and the `ObjectFileJITDelegate` interface.

## Integration Points

Expression JIT code can appear in LLDB's module and section model through this plugin, allowing target images, symbol lookup, section load addresses, and dumping to work with generated code. The delegate supplies the actual architecture, sections, and symbols, while `Target::SetSectionLoadAddress()` integrates the JIT sections with address resolution.

## Risks

The plugin rejects normal file and memory creation, so it only works when a delegate constructs it directly. Section `file_offset` values are reinterpreted as host pointers; incorrect delegate data can cause invalid reads. `ParseHeader()` and UUID/dependency/entry-point methods are intentionally minimal, which is appropriate for JIT modules but can surprise generic object-file consumers.

## Test/Build Signals

Build signals include plugin registration and linkage with core object-file and target components. Runtime signals include expression JIT modules showing usable sections and symbols, correct architecture/byte-order reporting, successful section load-address registration, `target modules dump sections/symtab` style inspection, and safe behavior when the delegate has expired.
