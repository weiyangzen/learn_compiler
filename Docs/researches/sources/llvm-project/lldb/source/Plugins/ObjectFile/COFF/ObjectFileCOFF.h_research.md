# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/COFF/ObjectFileCOFF.h

## Purpose
This header declares LLDB's COFF object-file plugin.

## Important APIs/data structures
`ObjectFileCOFF` derives from `ObjectFile`, stores a `std::unique_ptr<llvm::object::COFFObjectFile>` and `UUID m_uuid`, and declares plugin lifecycle, creation, module-spec, RTTI, and object-file protocol methods.

## Control flow
Instances are constructed privately with an already-created LLVM COFF object. LLDB then queries architecture, address size, byte order, sections, symbols, file type, and strata through the override methods.

## Dependencies
The header depends on LLDB `ObjectFile` and LLVM `Object/COFF.h`.

## Integration points
It is consumed by the COFF implementation and LLDB object-file plugin manager. The plugin provides object-file functionality for COFF `.obj` inputs while PE/COFF executable support is handled elsewhere.

## Risks
The comment names `ObjectFileELF`, which is stale and could confuse maintainers. `IsStripped` currently returns false with a FIXME about `/Z7` versus `/Zi`/`/ZI`; debug-info mode detection is incomplete.

## Test/build signals
Compilation checks object-file override compatibility. Tests should validate all reported metadata and ensure COFF object files are routed here rather than PECOFF executable readers.
