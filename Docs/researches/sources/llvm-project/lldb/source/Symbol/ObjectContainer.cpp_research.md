# Research: sources/llvm-project/lldb/source/Symbol/ObjectContainer.cpp

## Purpose
`ObjectContainer.cpp` implements the base object-container constructor and memory-based plugin discovery. Object containers represent archive, bundle, or other wrapping formats that contain object files for a module.

## Important APIs/data structures
- `ObjectContainer` derives from `ModuleChild` and stores a possibly distinct file spec, file offset, length, and shared `DataExtractor`.
- The constructor accepts a module, optional file, file offset/length, optional data buffer, and data offset, then initializes the extractor when data is available.
- `ObjectContainer::FindPlugin()` iterates registered object-container plugin callbacks for an in-memory header and buffer.

## Control flow
Construction records the module, copies the optional file spec, stores offset and length, creates a `DataExtractor`, and points it at the supplied data slice if present. `FindPlugin()` rejects null modules, records a scoped timer, iterates `PluginManager::GetObjectContainerCallbacks()`, skips entries without memory callbacks, invokes each callback with the module, data, process, and header address, and returns the first non-null container.

## Dependencies
The file depends on `ObjectContainer`, `Module`, `PluginManager`, `Process`, `DataExtractor`, `DataBufferSP`, `WritableDataBufferSP`, `FileSpec`, and LLDB timers.

## Integration points
Module loading uses object-container plugins to recognize formats that wrap object files, including memory-loaded cases. The plugin manager provides the extension point, and the returned `ObjectContainerSP` becomes part of object-file discovery for the module.

## Risks
Plugin order determines which container wins when multiple callbacks can parse the same data. Memory callbacks must validate buffer size and header data because this base method does not. The stored file can differ from the module file, so consumers must use the right file spec. A null module simply returns no plugin, which may hide caller setup errors.

## Test/build signals
Tests should register mock callbacks, verify null-module rejection, callback ordering, skipping null callbacks, first-success behavior, constructor data slicing into `DataExtractor`, and file/offset/length preservation. Runtime timer output can confirm plugin discovery paths during module loading.
