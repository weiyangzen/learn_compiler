# Research: sources/llvm-project/lldb/include/lldb/API/SBDebugger.h

## Purpose
`SBDebugger` is the top-level public API object for LLDB. It initializes and owns debugger instances, command interpreters, targets, platforms, IO, logging, categories, events, REPLs, traces, and global settings.

## Important APIs and Data Structures
The class exposes initialization/termination, create/destroy, broadcaster/progress/diagnostic events, async mode, init-file skipping, IO file/string controls, command interpreter access, process event handling, target/platform creation and lookup, source manager, platform SDK/current platform controls, editor/color/source-cache settings, architecture defaults, script interpreter info, version/build configuration, logging callbacks, destroy callbacks, input dispatch, prompt/terminal settings, type categories and formatters, statistics reset, command interpreter runs, REPL execution, and trace loading. `SBInputReader` is also declared for non-SWIG clients.

## Control Flow
Clients call static initialization, create a debugger, configure IO/settings, create targets/platforms, run commands or processes, handle events, and destroy/terminate when done. Many API calls delegate through the private `DebuggerSP`.

## Dependencies
The header includes `<cstdio>`, `SBDefines.h`, `SBPlatform.h`, and `SBStructuredData.h`. It references nearly every major SB API family and private initializer/scripting implementations.

## Integration Points
This is the root object for external embedding, scripting, command execution, event listening, formatter category management, REPLs, and trace loading. Many other SB classes friend it for access to private debugger state.

## Risks
Global initialization/termination ordering affects the whole process. IO ownership and deprecated `FILE *` APIs require care. Async event mode changes client behavior. Broad API surface means ABI, SWIG, and reproducer constraints are significant.

## Test/Build Signals
Tests should cover debugger create/destroy, IO redirection, target/platform management, command interpreter runs, event progress extraction, logging callbacks, formatter category lookup, REPL/trace error paths, and global init/terminate. Header compile and binding generation are essential signals.
