# Research: sources/gcc/libgomp/config/mingw32/affinity-fmt.c

## Purpose
Adapts libgomp's generic affinity-formatting implementation to MinGW by supplying a Windows-compatible `gethostname`.

## Important APIs/Data Structures
- Local helper `gomp_gethostname(char *name, size_t len)` wraps `GetComputerName`.
- The file redefines `gethostname` and sets `HAVE_GETHOSTNAME` before including `../../affinity-fmt.c`.

## Control Flow
- `gomp_gethostname` retrieves the computer name into a fixed buffer, truncates to the requested length if necessary, and mimics POSIX error behavior with `errno = EINVAL`.
- After macro substitution, all actual affinity-format logic is inherited from the shared source file.

## Dependencies
- Includes `libgomp.h`, string/stdio/stdlib headers, optional `unistd.h`/`inttypes.h`, `windows.h`, and `errno.h`.
- Integrates shared implementation from `../../affinity-fmt.c`.

## Integration Points
- Supplies platform details needed when libgomp formats affinity-related diagnostics or environment output on MinGW.

## Risks
- The truncation path intentionally omits a terminating NUL to match POSIX semantics; consumers must honor the return code.
- Behavior depends on the shared included C file, so macro setup must remain compatible.

## Test/Build Signals
- Build success requires Win32 headers and the generic included source to compile under MinGW.
- Runtime signal would be correct hostname insertion in affinity-format output.
