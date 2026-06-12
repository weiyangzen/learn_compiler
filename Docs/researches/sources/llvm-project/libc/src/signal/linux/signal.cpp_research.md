# Research: sources/llvm-project/libc/src/signal/linux/signal.cpp

## Purpose
Implements the simpler signal API by building a sigaction with SA_RESTART and returning the previous handler.

## Important APIs/Data Structures
Public API is a function-pointer-returning signal(int signum, void (*handler)(int)); uses a local signal_handler typedef.

## Control Flow
Initializes a sigaction with the new handler and SA_RESTART, calls sigaction(signum, &action, &old), returns SIG_ERR on failure or old.sa_handler on success.

## Dependencies
Includes "src/signal/signal.h", "hdr/signal_macros.h", "src/__support/common.h", "src/__support/macros/config.h", "src/signal/sigaction.h".

## Integration Points
Provides the traditional signal interface on top of the sigaction entrypoint.

## Risks
The local action does not explicitly initialize every sigaction field in this file; correctness relies on the struct usage expected by the implementation and tests.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
