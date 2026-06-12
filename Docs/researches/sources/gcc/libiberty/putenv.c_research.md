# Research: sources/gcc/libiberty/putenv.c

## Purpose
This file supplies a simple `putenv` implementation for environments that need libiberty’s supplemental version. Rather than storing the caller’s string directly, it translates the request into `setenv` or `unsetenv`.

## Important APIs/data structures
- `putenv` is the only function.
- It uses a temporary stack buffer allocated with `alloca` to isolate the variable name before calling `setenv`.

## Control flow
`putenv` searches the incoming string for `'='`. If present, it stack-allocates a buffer for the variable name, copies the name portion, null-terminates it, and calls `setenv(name, value, 1)`. If `'='` is absent, it calls `unsetenv(string)` and returns `0`.

## Dependencies
It depends on `config.h`, `ansidecl.h`, `stdlib.h`, `string.h`, `alloca` support, and host-provided `setenv`/`unsetenv`.

## Integration points
The file is a portability wrapper: projects linking libiberty can use `putenv` uniformly even where the system implementation is absent or unsuitable. The temporary `#define putenv libiberty_putenv` / `#undef putenv` pattern avoids symbol confusion during the include phase.

## Risks
Semantics differ from historical `putenv` implementations that keep the caller-provided string in the environment. Code that expects post-call mutation of the original buffer to affect the environment will not see that behavior here. The implementation assumes working `setenv` and `unsetenv`, so it is not a fully standalone environment subsystem.

## Test/build signals
There is no self-test, but the file carries embedded Texinfo-style documentation and a note that the body is verbatim from an older glibc implementation, which is the main provenance/build signal.
