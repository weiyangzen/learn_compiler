# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/DebugSymbols/SymbolLocatorDebugSymbols.cpp

## Purpose
Implements the Darwin `DebugSymbols` symbol locator. It finds matching dSYM bundles and symbol-rich executables through Apple's DebugSymbols framework, local filesystem conventions, shared cache metadata, and optional `dsymForUUID` execution.

## Important APIs/data structures
The plugin registers callbacks for executable lookup, symbol-file lookup, combined download, and dSYM bundle search. It dynamically resolves `DBGCopyFullDSYMURLForUUID` and `DBGCopyDSYMPropertyLists`, uses CoreFoundation wrapper helpers, `ModuleSpec`, `ObjectFile::GetModuleSpecifications`, `FileSpec`, `UUID`, `ArchSpec`, `HostInfo::GetSharedCacheImageInfo`, and source mapping lists. Helpers include `FindSymbolFileInBundle`, `FileAtPathContainsArchAndUUID`, dSYM-near-executable search functions, plist parsing, and `GetDsymForUUIDExecutable`.

## Control flow
Executable lookup first checks external lookup settings, loads DebugSymbols.framework functions, asks for a dSYM URL by UUID, records the dSYM path, then tries to identify a matching executable from the original path, shared cache, dSYM property lists, or a binary next to the dSYM. Symbol-file lookup first searches for a dSYM near the executable, then falls back to DebugSymbols framework lookup. Download lookup is gated by forced lookup or DebugSymbols preferences, invokes `dsymForUUID`, parses its plist output, and updates the module spec with symbol-rich executable, dSYM path, and source remappings.

## Dependencies
Depends on Darwin CoreFoundation, `dlopen`/`dlsym`, DebugSymbols.framework private APIs, LLDB module/object/plugin/host/target APIs, filesystem and VFS utilities, shared-cache host info, progress reporting, timers, logging, and shell command execution.

## Integration points
Registered as plugin `DebugSymbols` in the symbol locator registry on Darwin. It cooperates with `PluginManager::FindSymbolFileInBundle`, `DownloadObjectAndSymbolFile`, MacOSX symbol vendor dSYM loading, and module source mapping propagation.

## Risks
The implementation depends on private DebugSymbols.framework symbols and optional external `dsymForUUID` tooling. External lookup settings can disable framework lookup. Plist parsing and source-remapping version handling must match Apple conventions. Shell command execution has a long timeout and relies on valid plist output. The source is Darwin-specific and should remain platform-gated.

## Test/build signals
Darwin tests should cover framework lookup success/failure, dSYM bundle recursive search, local dSYM-near-executable patterns, `.dSYM.yaa` download flow, shared-cache executable fallback, `LLDB_APPLE_DSYMFORUUID_EXECUTABLE`, plist source remappings, architecture/UUID matching, and disabled external lookup.
