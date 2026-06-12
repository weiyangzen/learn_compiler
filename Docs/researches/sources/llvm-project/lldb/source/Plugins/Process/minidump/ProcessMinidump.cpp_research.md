# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/ProcessMinidump.cpp

## Purpose
Implements LLDB's minidump postmortem process plugin. It recognizes minidump files, initializes parser state, loads modules, creates placeholder modules when binaries are unavailable, creates threads, exposes memory/regions/process info, handles exception stop reasons, and provides a `process plugin dump` command.

## Important APIs/data structures
- Plugin APIs: `LLDB_PLUGIN_DEFINE`, `CreateInstance`, `Initialize`, `Terminate`, `CanDebug`, and `GetPluginDescriptionStatic`.
- Core-load path: `DoLoadCore`, `GetArchitecture`, `ReadModuleList`, `GetOrCreateModule`, `DoUpdateThreadList`, and `RefreshStateAfterStop`.
- Memory path: `ReadMemory`, `DoReadMemory`, `BuildMemoryRegions`, `DoGetMemoryRegionInfo`, and `GetMemoryRegions`.
- Module matching includes exact UUID, partial UUID, Breakpad `.text` hash, Facebook `.text` hash, and placeholder object-file fallback.
- Command classes implement `process plugin dump` with directory, Linux stream, and Facebook stream dump options.

## Control flow
`CreateInstance` checks the file magic, reads the full dump, and constructs the process. `DoLoadCore` creates the parser, validates architecture support, sets target architecture, caches thread and exception streams, sets signals, reads modules, merges architecture from the executable module, and sets the process id from dump metadata or fallback. Module loading deduplicates modules via parser filtering, detects WOW64 from `wow64.dll`, resolves local modules by UUID/hash/path, or creates `ObjectFilePlaceholder` modules and sets load addresses. Thread updates choose exception contexts over normal thread contexts and use WOW64 context extraction when needed. Stop refresh translates exception streams into Linux signal, Apple Mach exception, or generic exception stop reasons.

## Dependencies
Depends on `MinidumpParser`, `ThreadMinidump`, LLDB plugin manager, modules, target, dynamic loader, JIT loader list, memory regions, Unix signals, object-file placeholder, POSIX DYLD, StopInfoMachException, command interpreter classes, and LLVM magic/minidump utilities.

## Integration points
Registers as LLDB's `minidump` process plugin. Integrates with `ThreadMinidump` for register contexts, `ObjectFilePlaceholder` for unavailable modules, target image load addresses, process info reporting, AUXV access for Linux, and `PostMortemProcess` dynamic loader only for LLDB-generated minidumps.

## Risks
Minidumps vary widely by producer. Architecture support must stay synchronized with `ThreadMinidump`. Placeholder modules preserve address translation but lack real symbols. WOW64 detection by module name is heuristic. Dynamic loader is disabled for non-LLDB minidumps to avoid TLS issues, which may limit some runtime-derived information. The dump command prints raw stream bytes/text and must handle missing streams gracefully.

## Test/build signals
Built by `lldbPluginProcessMinidump`. Validation should load Windows/Linux/Apple/Android minidumps, cover supported architectures, exception stop reasons, PID fallback, module matching and placeholder creation, memory-region fallback augmentation, AUXV extraction, WOW64 behavior, disabled resume, no JIT loader setup, and `process plugin dump` output.
