# Research: sources/gcc/libstdc++-v3/config/io/basic_file_stdio.cc

## Purpose
Implements the stdio-backed `__basic_file<char>` operations that libstdc++ filebufs use to map C++ stream semantics onto `FILE*`, descriptors, and platform I/O calls.

## Important APIs/Data Structures
Defines internal helpers `fopen_mode`, `xwrite`, `xwritev`, `get_file_offset`, and implements every `__basic_file<char>` member declared in the header, including `open`, `sys_open`, `close`, `xsgetn`, `xsputn`, `xsputn_2`, `seekoff`, `sync`, `showmanyc`, and `native_handle`.

## Control Flow
`fopen_mode` maps `ios_base::openmode` combinations to concrete `fopen` mode strings, including `noreplace` cases. `sys_open(__c_file*)` flushes a supplied stream before attaching to it; `sys_open(int)` uses `fdopen` and disables buffering for stdin; `open(const char*)` and the wide-name overload call `fopen`/`_wfopen`. Reads use `fread` or `read` with EINTR retry; writes use `xwrite` or `writev` handling partial writes. `seekoff` dispatches to `fseek`/`fseeko` or `lseek`, `showmanyc` probes `ioctl(FIONREAD)`, `poll`, or file size via `fstat`, and `native_handle` exposes the underlying `FILE*`, OS handle, or descriptor depending on configuration.

## Dependencies
Depends on libc/OS headers such as `<fcntl.h>`, `<unistd.h>`, `<poll.h>`, `<sys/ioctl.h>`, `<sys/uio.h>`, `<sys/stat.h>`, plus large-file configuration macros and Windows `_get_osfhandle` support when enabled.

## Integration Points
This file is the concrete I/O backend for libstdc++ stream buffers. Higher-level iostream classes rely on its mode mapping, partial-write handling, file-position logic, and readiness heuristics.

## Risks
There are several portability-sensitive edges: `fopen` mode mapping must match the standard table, EINTR handling must be correct, `showmanyc` is heuristic and platform-dependent, and ownership tracking via `_M_cfile_created` must stay consistent. Native-handle behavior also differs materially across pure stdio, POSIX, and Windows configurations.

## Test/Build Signals
Build signal: compiled in stdio-backed iostream configurations with feature macros selecting available syscalls. Test signal: filebuf/iostream tests covering openmode combinations, partial writes, seek/tell, buffering, and native-handle exposure provide the strongest coverage.
