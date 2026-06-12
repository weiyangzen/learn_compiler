# Research: sources/llvm-project/lldb/include/lldb/Symbol/ObjectContainer.h

## Purpose
`ObjectContainer.h` defines the plugin interface for containers that hold one or more object files, such as static archives and universal/fat binaries. It separates container parsing from parsing a selected `ObjectFile`.

## Important APIs and Data Structures
`lldb_private::ObjectContainer` inherits `PluginInterface` and `ModuleChild`. It stores the container `FileSpec`, file or memory offset, byte size, and a `DataExtractorSP` for lazy parsing. Key virtual APIs include `ParseHeader()`, `GetObjectFile(const FileSpec *file)`, `GetArchitectureAtIndex`, `GetNumObjects`, and `GetNumArchitectures`. `FindPlugin` selects a container parser for in-memory data.

## Control Flow
LLDB constructs a container with module ownership and raw data. Plugin selection probes headers through `ParseHeader`. Once recognized, callers can enumerate architecture/object metadata and request an `ObjectFileSP` for the selected member. Single-architecture/simple containers can use default enumeration behavior, while archive/fat container plugins override it.

## Dependencies
The interface depends on `ModuleChild`, `PluginInterface`, `DataExtractor`, `Endian`, `FileSpec`, and LLDB private forward declarations. It returns `ObjectFileSP` and receives process-backed memory data in `FindPlugin`.

## Integration Points
Object containers sit before `ObjectFile` creation in module loading. They integrate with module ownership, plugin registration, process memory image loading, and file/archive member selection. They provide the path for LLDB to open nested object files without making each object parser understand every outer container format.

## Risks
The defaults for object/architecture counts return zero, so plugins must override consistently or callers may think a valid container is empty. `GetObjectFile` selection by `FileSpec *` must disambiguate archive members and architecture slices accurately. Lazy parsing through shared data requires correct lifetime management. Copying is disabled, so ownership and shared pointers are the intended transfer model.

## Test/Build Signals
Tests should cover plugin recognition, archive member lookup, multi-architecture enumeration, in-memory container parsing, invalid header rejection, and lifetime of extracted member object files. Build signals include successful subclass overrides of pure virtual `ParseHeader` and `GetObjectFile`.
