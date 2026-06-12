# Research: sources/gcc/libgfortran/runtime/main.c

## Purpose
Provides process-lifetime initialization and cleanup hooks for libgfortran and stores the program’s `argc`/`argv` for later runtime access.

## Important APIs/data structures
- `stupid_function_name_for_static_linking(void)`: forces constructor-bearing object inclusion during static linking.
- `set_args(int argc, char **argv)` and `get_args(int *argc, char ***argv)`: save and expose command-line arguments.
- Static constructor `init(void)` and destructor `cleanup(void)`.
- Saved globals `argc_save` and `argv_save`.

## Control flow
- `set_args` stores process arguments; `get_args` simply returns them by pointer.
- The constructor runs automatically at library load/startup, calling `init_variables()`, `init_units()`, optional `set_fpu()`, and `init_compile_options()`.
- The destructor closes open units via `close_units()`.

## Dependencies
- Includes `libgfortran.h`.
- Depends on initialization/cleanup helpers defined elsewhere: `init_variables`, `init_units`, `set_fpu`, `init_compile_options`, `close_units`, and `options.fpe`.

## Integration points
- This is the central runtime bootstrap for non-minimal libgfortran.
- Other files, notably `error.c`, call `stupid_function_name_for_static_linking()` to ensure this object is linked when needed.
- Front-end generated startup code calls `set_args`.

## Risks
- Constructor ordering matters: environment variables are intentionally initialized before units and compile options, but `init_compile_options()` is last, which may surprise future maintainers.
- Hidden global lifecycle code can complicate embedding or alternate startup environments.

## Test/build signals
- Static-linking behavior is explicitly called out with a PR reference, so regression tests around statically linked programs are relevant.
- Runtime tests should verify command-line retrieval and cleanup of preconnected/open units on normal termination.
- Constructor/destructor usage is compiler and platform sensitive, making build coverage across toolchains important.
