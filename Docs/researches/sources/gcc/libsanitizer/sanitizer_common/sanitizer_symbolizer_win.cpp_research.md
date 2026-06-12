# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_win.cpp

## Purpose
This file implements the Windows-specific symbolizer stack. It integrates the DbgHelp API for in-process symbolization, optionally layers `llvm-symbolizer.exe` ahead of it, and provides the Windows subprocess launch logic for external symbolizers.

## Important APIs/Data Structures
- Global function pointers such as `SymFromAddr`, `SymGetLineFromAddr64`, `SymInitialize`, and `UnDecorateSymbolName`: loaded dynamically from `dbghelp.dll`.
- `WinSymbolizerTool`: `SymbolizerTool` implementation backed by DbgHelp.
- `InitializeDbgHelpIfNeeded`: one-time runtime loader and configurator for DbgHelp.
- `ScopedHandle`: small RAII helper for Win32 HANDLE ownership inside subprocess startup.
- `ChooseSymbolizerTools` and `Symbolizer::PlatformInit`: Windows tool-selection and bootstrap logic.

## Control Flow
- `InitializeDbgHelpIfNeeded` loads `dbghelp.dll`, resolves all required entry points, tries `SymInitialize`, and if initialization fails assumes the process may have already initialized DbgHelp with conflicting options, then attempts cleanup and reinitialization.
- After DbgHelp is ready, it extends the symbol search path with the executable directory so nearby PDB files remain discoverable after relocation.
- `WinSymbolizerTool::SymbolizePC` queries symbol name and source line with DbgHelp, stores the function name and offset unconditionally when a symbol is found, but reports success only when file/line information was also resolved so later tools can still try a better answer.
- `Demangle` uses `UnDecorateSymbolName` only for names prefixed with `\01`, matching the encoded form expected by this runtime.
- `SymbolizerProcess::StartSymbolizerSubprocess` creates inheritable pipes, builds a quoted command line, launches the child with redirected stdio, and transfers the surviving pipe endpoints into `input_fd_`/`output_fd_`.
- `ChooseSymbolizerTools` first attempts `llvm-symbolizer.exe` from a configured path or PATH search, then always appends the DbgHelp-based tool.

## Dependencies
- Windows-only build gate `SANITIZER_WINDOWS`.
- `sanitizer_dbghelp.h` and Win32 process, handle, and library loading APIs.
- Shared symbolizer internals for `LLVMSymbolizer`, `SymbolizerProcess`, allocator types, and runtime flags.

## Integration Points
- Supplies the Windows `PlatformInit` implementation for `Symbolizer`.
- Works with the shared report and stack trace layers through `SymbolizerTool`.
- The external-tool path mirrors POSIX policy conceptually, but Windows-specific process creation and handle management live here.

## Risks
- DbgHelp is process-global and effectively single-threaded; if the target program also uses it with incompatible settings, symbolization can become unstable or wrong, which the file warns about explicitly.
- Dynamic loading means missing or mismatched `dbghelp.dll` exports are fatal.
- The `Demangle` helper uses a static buffer and therefore is not reentrant.

## Test/Build Signals
- The warning block around failed `SymInitialize` is a strong runtime signal for a known integration hazard.
- Returning partial success only when file/line data exists indicates deliberate fallback interoperability with `llvm-symbolizer`.
- The code only compiles on Windows and exercises both dynamic-library loading and subprocess creation, so integration testing is more important than unit testing here.
