# Research: sources/gcc/libgm2/libm2log/Break.c

## Purpose
This file implements SIGINT handling support for the legacy/logging-oriented Modula-2 library. It lets Modula-2 code enable or disable Ctrl-C handling and maintain a stack of callback procedures to run when `SIGINT` arrives.

## Important APIs/data structures
- Callback type: `typedef void (*PROC)(void)`.
- Linked-list node: `struct plist { PROC proc; struct plist *next; }`.
- Global handler stack head: `static struct plist *head`.
- Exported functions: `Break_EnableBreak`, `Break_DisableBreak`, `Break_InstallBreak`, `Break_UnInstallBreak`.
- Signal API: `signal(SIGINT, ...)`.

## Control flow
When signal support exists, `Break_EnableBreak` installs `localHandler` as the SIGINT handler, and `Break_DisableBreak` ignores SIGINT entirely. `Break_InstallBreak` allocates a new list node, pushes it onto `head`, and stores the callback. `localHandler` ignores its integer signal parameter and invokes only the procedure at the top of the stack if one exists. `Break_UnInstallBreak` pops and frees the top node if present. Without signal support, the file compiles no-op stubs.

## Dependencies
- `config.h` feature macros.
- Standard headers for `signal`, `malloc`, `perror`, and `exit`.

## Integration points
- Built into `libm2log` as the native support for the `Break` module.
- Likely paired with Modula-2 modules such as `Break.mod` and terminal/debugging modules listed in the same library makefile.
- Uses plain C linkage without the runtime registration pattern seen in ISO/PIM wrappers.

## Risks
- The signal handler calls an arbitrary callback directly, which is unsafe unless that callback is async-signal-safe.
- Only the most recently installed callback runs; lower stack entries are ignored until explicitly popped.
- Memory allocation failure is process-fatal.
- There is no synchronization around the handler stack, so concurrent installs/uninstalls are unsafe.

## Test/build signals
- Build success depends on `HAVE_SIGNAL_H` deciding whether the real or stub implementation compiles.
- Runtime tests should verify handler push/pop order and that SIGINT dispatch reaches only the current top callback.
- Signal-safety limitations are a behavioral risk that ordinary build tests will not catch.
