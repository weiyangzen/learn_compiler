# Research: sources/linux/include/uapi/linux/signalfd.h

## Purpose
`signalfd.h` defines the userspace ABI for receiving signals through a file descriptor. It provides flags and the fixed record layout returned by `read()` on a signalfd.

## Important APIs/Data Structures
`SFD_CLOEXEC` and `SFD_NONBLOCK` map to open-file flags. `struct signalfd_siginfo` contains signal number, errno, code, pid/uid, fd, tid, band, overrun/trap/status fields, integer/pointer payloads, user/system times, fault address, address LSB, syscall, call address, architecture, and padding reserved to maintain a fixed record size.

## Control Flow
Userspace blocks signals in the normal signal mask, creates a signalfd for that mask, and reads `signalfd_siginfo` records when signals are pending. The kernel converts pending signal metadata into the fixed structure and consumes signals according to signalfd semantics.

## Dependencies
The header depends on Linux fixed-width types and `linux/fcntl.h` for flag values.

## Integration Points
Integration points include event loops using `poll`/`epoll`, service managers, language runtimes, sandbox supervisors, and kernel signal delivery paths.

## Risks
Applications must block signals in all relevant threads or handlers may receive them instead of the signalfd. The structure has architecture-specific fields for syscall and fault context, so consumers must check signal code before interpreting optional fields. Padding must remain zero-compatible for ABI stability.

## Test/Build Signals
Signals include signalfd creation/read tests, epoll readiness tests, realtime signal queue ordering, payload delivery through `sigqueue`, nonblocking behavior, and structure-size checks.

