# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Default/SymbolLocatorDefault.cpp

## Purpose
Implements LLDB's default local symbol locator. It validates the module executable path and searches local directories for separate debug files.

## Important APIs/data structures
Key methods are `LocateExecutableObjectFile`, `LocateExecutableSymbolFile`, and `DownloadObjectAndSymbolFile`. It uses `ModuleSpec`, `FileSpecList`, `ObjectFile::GetModuleSpecifications`, UUID-derived `.build-id` paths, target default debug search paths, and global `symbols.enable-external-lookup`.

## Control flow
Executable lookup succeeds only when the requested file exists and object-file specifications match the requested module spec. Symbol-file lookup first accepts an absolute explicit symbol file, then builds a search path list from defaults, module directory, current directory, and platform debug directories. It tries `.build-id/<xx>/<rest>.debug`, direct symbol filenames, `.debug` subdirectories, and `/usr/lib/debug`-style mirrored paths, validating UUID when available.

## Dependencies
Depends on LLDB module/object-file APIs, host filesystem utilities, target default search paths, and platform-specific FreeBSD/NetBSD debug directory logic.

## Integration points
Registered as plugin `Default` and used by `PluginManager` as the local fallback. Symbol vendors for ELF, PE/COFF, and wasm rely on it after preparing a `ModuleSpec`.

## Risks
It only handles local lookup and returns false for download. For files with multiple module specs it has a special PE i386/i686 compatibility case; other multi-arch cases assert as unsupported for symbol vendors. UUID-less debug files are accepted, which is necessary for some `.dwp` files but can reduce precision.

## Test/build signals
Tests should cover explicit absolute symbol file, build-id debug path, `.debug` sibling, mirrored `/usr/lib/debug` path, disabled external lookup, UUID validation, and PE compatible duplicate specs.
