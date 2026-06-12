# Research: sources/linux/tools/include/nolibc/crt.h

## Purpose

`crt.h` implements the common C runtime startup path for nolibc. Architecture-specific `_start` code passes the initial stack to `_start_c()`, which prepares `argc`, `argv`, environment, auxiliary vector, constructors, destructors, and `main()`.

## Important APIs and Data Structures

Important symbols are weak `environ`, weak `_auxv`, `_start_c()`, constructor arrays `__preinit_array_*` and `__init_array_*`, destructor array `__fini_array_*`, and `__nolibc_program_invocation_short_name()`. It also references `__stack_chk_init()`, `exit()`, and `strrchr()`.

## Control Flow

`_start_c()` initializes stack protector state, decodes the initial stack layout into `argc`, `argv`, `envp`, and `_auxv`, sets program invocation globals when errno support is enabled, runs preinit and init arrays, calls `main`, runs fini callbacks in reverse order, and exits with the program's return code.

## Dependencies

The header depends on `compiler.h` for sanitizer suppression and is disabled under `NOLIBC_NO_RUNTIME`. It assumes architecture code provides a correct `_start` bridge and later nolibc headers provide `exit()` and string support.

## Integration Points

All architecture entrypoint headers call into `_start_c()`. `getenv()`, `getauxval()`, errno program-name globals, stack protector code, and application constructors/destructors integrate through this file.

## Risks

The initial stack parsing must match the Linux process ABI exactly. Weak symbols and constructor arrays must not be optimized away incorrectly. Runtime-disabled builds must avoid depending on globals that are only initialized here.

## Test and Build Signals

Signals include static nolibc binaries reaching `main`, correct environment and auxiliary-vector access, constructor/destructor execution order, stack-protector initialization, and clean builds with `NOLIBC_NO_RUNTIME`.
