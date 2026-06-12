# Research: sources/gcc/libgm2/libm2pim/errno.cc

## Purpose
This file exposes the process-local `errno` value to Modula-2 code through a simple wrapper. It exists to hide header/configuration differences behind a stable gm2 export.

## Important APIs/Data Structures
The only substantive API is `geterrno`, which returns the current `errno` or `-1` when neither `<errno.h>` nor `<sys/errno.h>` is available. The remainder of the file is the standard gm2 lifecycle scaffolding: empty `init`, `fini`, `dep`, and constructor-based registration.

## Control Flow
Control flow is trivial. `geterrno` checks the compile-time availability of errno headers and either returns the current thread/process errno slot or a sentinel `-1`. No state is stored in the module.

## Dependencies
The implementation depends on `config.h`, optional errno headers, and `m2rts.h` for module registration.

## Integration Points
This wrapper lets other libm2pim modules or Modula-2 code query host-system error status after calling lower-level wrappers such as socket, file, or termios helpers. Registration under the `"errno"` module name integrates it into the gm2 runtime module list.

## Risks
The `-1` fallback conflates "errno unavailable at build time" with a possible real error code on platforms where `errno` values are also negative in higher-level abstractions. The wrapper only reads `errno`; it does not snapshot or preserve it across other calls. Its usefulness therefore depends on callers reading it immediately after the underlying failing operation.

## Test/Build Signals
Successful build is mostly a header/configuration question. Runtime validation would require forcing a known libc failure and confirming `geterrno` returns the expected error code before any intervening calls overwrite it. The file itself has no direct tests beyond constructor-based registration.
