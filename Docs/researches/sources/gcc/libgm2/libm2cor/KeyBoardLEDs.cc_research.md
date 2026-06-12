# Research: sources/gcc/libgm2/libm2cor/KeyBoardLEDs.cc

## Purpose
This file exposes keyboard LED control to GNU Modula-2 coroutine library code. On Linux it toggles scroll-lock, num-lock, and caps-lock LEDs through `/dev/tty` and keyboard ioctls; on non-Linux platforms it compiles to no-op stubs so the module still links.

## Important APIs/data structures
- Exported C entry points: `m2cor_KeyBoardLEDs_SwitchScroll`, `SwitchNum`, `SwitchCaps`, `SwitchLeds`.
- Runtime hook symbols: `m2cor_M2_KeyBoardLEDs_init`, `fini`, `dep`, `ctor`.
- Module state: static `fd` and `initialized`.
- Linux APIs: `open("/dev/tty", O_RDONLY)`, `ioctl(..., KDGETLED, ...)`, `ioctl(..., KDSETLED, ...)`, `LED_SCR`, `LED_NUM`, `LED_CAP`.
- Runtime integration API: `m2pim_M2RTS_RegisterModule`.

## Control flow
On Linux, each public LED mutator first calls `initialize_module`. That function lazily opens `/dev/tty` once, marks the module initialized, and aborts the process via `perror` plus `exit(1)` if the tty cannot be opened. The individual mutators then read the current LED bitmask, set or clear the relevant bit, and write the updated mask back. `SwitchLeds` is just a sequential composition of the three individual operations.

On non-Linux builds, all exported mutators and the init hook are empty functions. In either case, the constructor registers the module with the Modula-2 runtime so it can participate in runtime-managed initialization.

## Dependencies
- `config.h` for platform gating.
- `m2rts.h` for runtime registration.
- Linux-only headers `linux/kd.h`, `sys/ioctl.h`, `fcntl.h`, and related POSIX headers.

## Integration points
- Built into `libm2cor` via that library's makefiles.
- Uses the PIM runtime registration path even though the source lives in `libm2cor`, which ties coroutine support back to the shared Modula-2 runtime/module loader.
- Export naming follows the `m2cor_...` prefix convention expected by generated Modula-2 bindings.

## Risks
- Error handling is process-fatal for `/dev/tty` open failure, which is severe for library code.
- The code ignores `ioctl` return values after assignment to `r`, so LED read/write failures are silent.
- `initialized` and `fd` are unsynchronized globals; concurrent first use is not thread-safe.
- Non-Linux builds succeed structurally but provide no behavior, so callers may see platform-dependent semantics with no explicit runtime warning.

## Test/build signals
- Linux builds need keyboard and tty headers plus `config.h` to define `linux`.
- Runtime validation is manual: invoking the exported functions on a Linux console should visibly change LED state.
- Non-Linux builds should still link cleanly because the stub functions and constructor are always present.
