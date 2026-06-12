# Research: sources/llvm-project/lldb/source/Host/common/File.cpp

## Purpose
`File.cpp` implements LLDB's base `File` behavior, native descriptor/stream-backed file operations, POSIX open-option conversion, formatted output, permission queries, and serial-port setup. It provides the common host file abstraction used by process launching, logging, stream wrappers, and file caches.

## Important APIs and Data Structures
`File` supplies virtual defaults for `Read`, `Write`, `Close`, `Flush`, `Sync`, seeking, stream/descriptor access, interactivity checks, and open option conversion. `NativeFileBase` stores either an integer descriptor or `FILE *`, ownership flags, open options, and mutexes guarding descriptor/stream state. `SerialPort` extends `NativeFile` with saved terminal state and parsed URL options such as baud, parity, parity-check, and stop bits.

## Control Flow
Mode conversion maps LLDB `OpenOptions` to C stream mode strings and POSIX flags. Base `File` methods return unsupported or invalid defaults. `NativeFileBase::GetStream` lazily wraps a descriptor with `fdopen`, duplicating non-owned descriptors so `fclose` ownership is correct. `Close` flushes or closes owned stream/descriptor resources, resets lazy terminal state, and clears options. `Read` and `Write` reject incompatible open modes, retry descriptor syscalls after signals, optionally chunk very large Darwin IO, and fall back to `fread`/`fwrite` for streams. `SerialPort::Create` verifies tty interactivity, switches the terminal to raw mode, then applies optional serial settings.

## Dependencies
The file uses LLDB `Status`, `FileSpec`, `DataBufferHeap`, `FileSystem`, `Host`, and `Terminal` facilities, plus LLVM `Expected`, UTF utilities, errno helpers, filesystem support, and string parsing. It relies on POSIX APIs such as `read`, `write`, `lseek`, `close`, `fstat`, `fdopen`, and `dup`.

## Integration Points
`FileSystem::Open` constructs `NativeFile` instances that use this implementation. `StreamFile`, process file actions, shell-command output capture, and remote file-cache operations use the read/write/seek surface. Serial ports integrate with connection URLs that pass query-string options into `SerialPort::OptionsFromURL`.

## Risks
Descriptor/stream dual ownership is subtle: converting a descriptor to a stream changes close responsibility. `PrintfVarArg` reports the requested formatted size after a `Write` call and does not validate partial writes. Stream reads returning zero are converted to `"feof"` or `"ferror"` statuses, so EOF may look like a failure to callers. Platform subclasses must override unsupported pieces such as waitable handles and file-spec discovery.

## Test/Build Signals
Build signals include POSIX headers, Darwin max read/write chunk defines, and terminal support. Tests should exercise option-to-mode mapping, read/write permission failures, descriptor-to-stream conversion, close ownership combinations, seeking, permission queries, partial IO, and serial option parsing.
