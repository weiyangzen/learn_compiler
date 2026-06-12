# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtilLinux.cpp

## Purpose
Provides Linux/BSD/Emscripten-specific implementations for command execution, output discard, and thread naming.

## Important APIs and Data Structures
Implements `ExecuteCommand`, `DiscardOutput`, and `SetThreadName`. It interprets `system()` status using `WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED`, and `SIGINT`.

## Control Flow
`ExecuteCommand` converts a `Command` to a shell string, runs it with `system`, maps normal exits to exit status, maps SIGINT to the fuzzer's interrupt exit code, and otherwise returns raw status. `DiscardOutput` redirects an fd to `/dev/null`.

## Dependencies
Compiled for Linux, NetBSD, FreeBSD, or Emscripten. Depends on `FuzzerCommand.h`, `FuzzerInternal.h`, signal/wait APIs, and pthread naming APIs where available.

## Integration Points
Used by crash-resistant merge and other subprocess workflows on POSIX-like non-Darwin platforms.

## Risks
Shell-string execution inherits quoting and shell behavior from `Command::toString`. Thread name APIs vary by platform and signature, handled with preprocessor branches.

## Test and Build Signals
Tests should validate command exit-code mapping, SIGINT mapping, quiet output redirection, and platform-specific thread name compilation.
