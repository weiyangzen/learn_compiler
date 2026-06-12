# Research: sources/llvm-project/lldb/source/Host/posix/FilePosix.cpp

## Purpose
Implements `NativeFilePosix`, the POSIX-specific `NativeFileBase` backend. It exposes waitable file descriptors, syncing, terminal/interactivity detection, path recovery from descriptors, and offset-based reads/writes using POSIX syscalls.

## Important APIs/Data Structures
Key methods are the constructors from `FILE *` and fd, `GetWaitableHandle`, `Sync`, `CalculateInteractiveAndTerminal`, `GetFileSpec`, `Read`, and `Write`. The implementation updates lazy flags for interactivity, real terminal status, and color support.

## Control Flow
Construction from `FILE *` verifies requested open options against `fcntl(F_GETFL)` in debug builds. `Sync` calls `fsync` when the descriptor is valid. `CalculateInteractiveAndTerminal` checks `isatty`, queries `TIOCGWINSZ`, and asks LLVM whether the descriptor supports colors. `GetFileSpec` uses Darwin `F_GETPATH`, Linux `/proc/self/fd/<fd>`, or returns unsupported elsewhere. `Read` and `Write` call `pread`/`pwrite`, update the caller's offset by the number of bytes transferred, and clear byte counts on error. Darwin builds chunk very large transfers to `INT_MAX`.

## Dependencies
Depends on `NativeFileBase`, `FileSpec`, `Status`, LLVM errno/process helpers, and POSIX `fcntl`, `fsync`, `isatty`, `ioctl`, `readlink`, `pread`, and `pwrite`.

## Integration Points
Used by LLDB's generic `File` and `IOObject` layers anywhere a POSIX file descriptor becomes an LLDB file, including connection fds, command IO, logging, and process launch redirection.

## Risks
`GetFileSpec` is platform-limited and `/proc` dependent on Linux. Terminal detection can classify pseudo-terminals based on window size and color support. Offset-based read/write behavior depends on `pread`/`pwrite`; callers must pass and preserve offsets correctly. Debug-only mode assertions can catch mismatched ownership/open options during development.

## Test/Build Signals
Signals include unit tests for descriptor path lookup, offset read/write, invalid descriptor errors, terminal detection, and sync behavior. Build sensitivity is highest around Darwin `F_GETPATH`, Linux `/proc`, `MAX_READ_SIZE`, and termios/ioctl availability.
