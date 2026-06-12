# Research: sources/linux/samples/kdb/kdb_hello.c

## Purpose

KDB sample module that registers a simple `hello` command in the kernel debugger.

## Important APIs and Data Structures

Uses `kdbtab_t`, `kdb_register()`, `kdb_unregister()`, `kdb_printf()`, and returns `KDB_ARGCOUNT` for invalid argument counts.

## Control Flow

Init registers the static command table entry. When invoked from KDB, the callback prints either `Hello world!` or a greeting for the supplied string. Exit unregisters the command.

## Dependencies

Depends on KDB support, module infrastructure, and KDB command dispatch.

## Integration Points

Built with `CONFIG_SAMPLE_KDB`; the command appears in KDB while the module is loaded.

## Risks

The callback checks `argc > 1` but then reads `argv[1]` when `argc` is nonzero, which may not match the intended KDB argc convention; command name collisions are possible.

## Test and Build Signals

Build with KDB sample enabled. Runtime signals are successful module load, `hello` visible/invokable in KDB, expected output, and command removal on unload.
