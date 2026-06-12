# Research: sources/gcc/libgo/runtime/go-libmain.c

## Purpose
This file provides the startup constructor used when Go code is built as a library rather than as the main executable.

## Important APIs/Data Structures
Important pieces include `__go_init`, the detached-thread entry `gostart`, Solaris helpers `read_file` and `read_cmdline`, and the small `struct args` used to pass `argc`/`argv` into the startup thread. On non-AIX systems it also installs `__go_init` in `.init_array`.

## Control Flow
When the library is loaded, `__go_init` captures arguments (including Solaris `/proc` fallbacks), marks the binary as archive mode, enables cgo mode, initializes CPU and signal state, allocates an argument bundle, and launches a detached thread running `gostart`. That thread performs the actual runtime bootstrap sequence (`runtime_ginit`, `runtime_check`, `runtime_args`, `runtime_osinit`, `runtime_schedinit`, launch `runtime_main`, then `runtime_mstart`) and finally aborts if control ever returns unexpectedly.

## Dependencies
It depends on pthreads, runtime startup functions, linker/loader constructor support, and Solaris/AIX platform quirks handled by conditional code and comments.

## Integration Points
This is the startup path for `-buildmode=c-archive` and `-buildmode=c-shared`. It pairs with `go-cgo.c`, since exported Go functions may need to wait until this asynchronous initialization thread completes enough runtime setup.

## Risks
Library startup is inherently delicate because it runs during process initialization and on a detached thread. Constructor ordering, argument discovery on Solaris, or incorrect cgo/signal initialization ordering can all cause failures that differ from ordinary executable startup.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
