# Research: sources/llvm-project/lldb/source/Commands/CommandObjectGUI.cpp

## Purpose
This file implements LLDB's `gui` command, which switches the debugger into the curses-based GUI mode when supported and when the current input/output streams are interactive terminal streams.

## Important APIs/Data Structures
`CommandObjectGUI` derives from `CommandObjectParsed`. The implementation uses `Debugger`, `FileSP`, `IOHandlerSP`, and `IOHandlerCursesGUI`. Build-time availability is controlled by `LLDB_ENABLE_CURSES`.

## Control Flow
`DoExecute` is compiled in two variants. With curses enabled, it fetches debugger input and output files, verifies real terminal and interactive input conditions, creates an `IOHandlerCursesGUI`, and runs it asynchronously through the debugger. If the terminal checks fail, it reports that an interactive terminal is required. Without curses support, it reports that LLDB was not built with GUI support.

## Dependencies
The command depends on `lldb/Core/IOHandlerCursesGUI.h`, debugger IO stream state, and `lldb/Host/Config.h` for the curses build flag. It uses standard command return status/error reporting.

## Integration Points
The command integrates with the debugger IO handler stack, adding the curses GUI as an asynchronous IO handler. It is exposed as a simple parsed command with no extra arguments or options.

## Risks
The command must not start curses mode for non-interactive streams, redirected IO, or unsupported builds. Incorrect terminal detection could hang or corrupt output. The asynchronous IO handler must be non-null before being run, but status is set success even if allocation produces a null pointer after the terminal checks.

## Test/Build Signals
Build should be checked with both `LLDB_ENABLE_CURSES` on and off. Runtime tests should cover non-interactive invocation error handling and, in an interactive terminal build, successful creation and scheduling of the curses GUI handler.
