# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_linux.cpp

## Purpose
`sanitizer_linux.cpp` is the low-level POSIX/Linux-family platform layer for sanitizer runtimes. It provides syscall-backed implementations of file, memory, process, thread, signal, timing, environment, `/proc`, ELF mapping, address-space, fault-context, ASLR, and randomness helpers. Despite the filename, the file is compiled for Linux, FreeBSD, NetBSD, Solaris, and Haiku under platform guards, with many Linux-only branches.

## Important APIs/Data Structures
- `SetSigProcMask`, `BlockSignals`, and `ScopedBlockSignals` provide signal-mask management for runtime-internal critical regions.
- `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_madvise`, `internal_open`, `internal_read`, `internal_write`, `internal_stat`, `internal_fstat`, `internal_execve`, and similar functions implement sanitizer libc wrappers using `internal_syscall` when possible.
- `linux_dirent` models the kernel `getdents` result format used by `ThreadLister`.
- `ThreadLister` enumerates `/proc/<pid>/task` and loads per-thread status files while detecting incomplete directory reads.
- `GetMaxVirtualAddress`, `GetMaxUserVirtualAddress`, `GetPageSize`, `ReadBinaryName`, `ReadLongProcessName`, `LibraryNameIs`, and `ForEachMappedRegion` expose process layout information to the rest of sanitizer_common.
- `SignalContext::{GetWriteFlag,IsTrueFaultingAddress,DumpAllRegisters,InitPcSpBp}` translates platform `ucontext_t`/`siginfo_t` data into sanitizer-neutral crash reporting fields.
- `CheckASLR`, `CheckMPROTECT`, `CheckNoDeepBind`, and `GetRandom` enforce platform constraints and runtime initialization needs.

## Control Flow
The file first installs architecture-specific syscall shims, then layers sanitizer libc APIs on top of them. File and memory wrappers choose syscall variants by OS, word size, and architecture, including `statx`, `newfstatat`, `fstatat64`, and kernel-stat conversions. Process discovery code reads arguments/environment either from platform process metadata or Linux `/proc`. Thread enumeration opens `/proc/<pid>/task`, reads directory entries in a growing buffer, marks results incomplete on kernel short-read hazards, and can validate a thread by reading `PPid:` from `status`.

Initialization-related helpers compute page size, virtual address limits, and binary name early without depending heavily on intercepted libc. Later sections implement architecture-specific clone assembly, signal write/read decoding, register dumping, and platform checks. Entropy retrieval tries `getentropy`, then `getrandom`, then `/dev/urandom`.

## Dependencies
This file depends on sanitizer_common headers for internal libc, atomics, flags, placement utilities, proc maps, signal context, and platform limits. It also consumes architecture syscall include files such as `sanitizer_syscall_linux_x86_64.inc`, `sanitizer_syscall_linux_riscv64.inc`, and `sanitizer_syscall_generic.inc`. External dependencies are kernel syscalls, `/proc`, ELF program headers, `ucontext_t`, `siginfo_t`, and platform libc entry points where direct syscalls are unavailable.

## Integration Points
The exported wrappers are used throughout sanitizer_common and tool runtimes anywhere early, interceptor-safe OS services are required. `ThreadLister` supports stop-the-world and leak/thread accounting code. Signal context helpers feed sanitizer crash reports and stack unwinding. `ForEachMappedRegion`, process-name readers, and address-limit helpers integrate with module discovery, symbolization, and shadow-memory placement. `CheckNoDeepBind` guards dynamic loading because `RTLD_DEEPBIND` can bypass sanitizer interceptors.

## Risks
The largest risks are architecture drift and early-init assumptions: syscall numbers, clone ABI, signal-context register layouts, and stat structures differ sharply by platform. The direct signal restorer path is explicitly cautioned as dangerous if `sa_restorer` is wrong. `/proc` thread enumeration can be incomplete during concurrent thread exits, so callers must respect the `Incomplete` result. Randomness fallback has a close-on-error leak risk in the `internal_read` error branch because the code returns before `internal_close(fd)`.

## Test/Build Signals
Useful build signals are compiler-rt sanitizer_common builds across Linux architectures, FreeBSD/NetBSD/Solaris/Haiku guarded configurations, and assembly compile coverage for `internal_clone`. Runtime signals include sanitizer_common tests for setuid signal masking, deep-bind rejection, binary-name reading, `/proc` thread listing under churn, `GetRandom`, ASLR/MPROTECT checks, and crash reports that print correct PC/SP/BP and write/read access kind.
