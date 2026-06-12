# Research: sources/llvm-project/lldb/test/API/commands/process/attach/attach_denied/main.cpp

## Purpose
This C++ source is a target-side fixture for denied LLDB process attach handling. It supplies deterministic process, output, register, signal, or file-system behavior that the sibling LLDB API test observes through debugger commands.

## Important APIs/data structures
- Includes: `errno.h`, `fcntl.h`, `signal.h`, `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`, `sys/types.h`, `sys/ptrace.h`, `sys/stat.h`, `sys/wait.h`.
- Macros/preprocessor definitions: `ATTACH_REQUEST`, `DETACH_REQUEST`.
- Functions defined in this file: `writePid`, `signal_handler`, `main`.
- Global/static state visible in the source: `bool res = true;`, `int status = 0;`.
- Notable runtime/library calls: `printf`, `fprintf`, `pause`, `fork`, `ptrace`, `waitpid`, `signal`, `open`, `write`, `rename`, `kill`.

## Control flow
- Execution enters `main` when the LLDB test launches or attaches to the fixture.
- The fixture performs the file, argument, thread, signal, register, or output actions encoded by the functions and calls above.
- Many lines are intentionally simple stop points or synchronization points so the Python test can set breakpoints, continue, interrupt, detach, inspect registers, or read generated files.

## Dependencies
- Depends on the C/C++ standard library and platform headers listed above.
- Some fixtures depend on LLDB test support headers such as `attach.h` or `pseudo_barrier.h` when those includes appear in the file.
- The sibling Makefile controls compiler language, executable name, thread support, and any architecture-specific build flags.

## Integration points
- Integrated by the sibling Makefile as the executable under test.
- Integrated by the sibling Python test through breakpoints, process launch/attach commands, expected stdout/stderr, files written in the working directory, or register state.
- Source comments such as stop markers and named functions/globals are part of the debugger-facing contract because tests often match them by line, symbol, or expression.

## Risks
- Timing loops, sleeps, thread joins, pause calls, or signal handling can become flaky under slow machines or remote targets.
- Architecture-specific instructions or registers require matching hardware, kernel, compiler, and debugger support.
- The fixture must preserve simple names and source locations used by tests for breakpoints and expression evaluation.

## Test/build signals
- Source size: 108 lines, 2752 bytes.
- Build success is provided by the sibling Makefile and `Makefile.rules`.
- Runtime success is observed by the Python test through process state, command output, generated files, return status, or register values.
