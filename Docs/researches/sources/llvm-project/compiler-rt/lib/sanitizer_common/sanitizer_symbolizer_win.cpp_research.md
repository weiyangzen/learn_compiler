# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_win.cpp

## Purpose
Implements Windows-specific sanitizer symbolizer support. It combines `llvm-symbolizer.exe` subprocess support with a DbgHelp-backed fallback that can resolve PDB symbols and source lines.

## Important APIs and Data Structures
Global function pointers mirror DbgHelp APIs such as `SymFromAddr`, `SymGetLineFromAddr64`, and `UnDecorateSymbolName`. `InitializeDbgHelpIfNeeded` loads and configures DbgHelp. `WinSymbolizerTool` implements PC symbolization and demangling. `ScopedHandle` manages temporary Windows handles during subprocess startup. `SymbolizerProcess::StartSymbolizerSubprocess` creates inherited pipes and launches external symbolizer processes.

## Control Flow
Tool selection honors `symbolize`, expands `%` substitutions in user paths, optionally creates `LLVMSymbolizer`, and always adds `WinSymbolizerTool`. DbgHelp initialization imports functions, sets symbol options, attempts `SymInitialize`, warns and retries if the client already initialized DbgHelp, and appends the executable directory to the symbol search path. PC symbolization resolves a symbol first, then file/line; it returns success only when file/line is available so earlier external tools can be preferred for partial results.

## Dependencies
Compiled only under `SANITIZER_WINDOWS`, the file depends on `sanitizer_dbghelp.h`, sanitizer symbolizer internals, Windows process and handle APIs, common flags, path lookup, and internal string formatting.

## Integration Points
`Symbolizer::PlatformInit` provides the Windows tool chain to the common `Symbolizer`. The generic `LLVMSymbolizer` command protocol uses this file's Windows subprocess launcher. `InitializeDbgHelpIfNeeded` is also documented as requiring synchronization with other DbgHelp calls because DbgHelp is effectively single-threaded.

## Risks
DbgHelp may already be initialized by the application with incompatible flags, and the file warns that symbolization could crash or produce wrong results. Command-line construction supports only simple quoted arguments without embedded quotes or trailing backslashes. DbgHelp function pointers are global and initialization state is not protected by a local mutex here. Symbol search path manipulation may fail silently after warnings, reducing PDB discovery.

## Test and Build Signals
Windows compiler-rt builds validate the platform gates and DbgHelp declarations. Runtime tests should cover PDB-backed file/line resolution, fallback ordering with and without `llvm-symbolizer.exe`, user-specified external paths, decorated symbol demangling, and applications that initialize DbgHelp before sanitizer.
