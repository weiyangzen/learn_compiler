# Research: sources/gcc/libssp/ssp-local.c

## Purpose
Supplies a hidden-visibility alias, `__stack_chk_fail_local`, for targets where calling a hidden symbol avoids extra global-pointer or PLT setup.

## Important APIs/data structures
- Declares external `void __stack_chk_fail(void)`.
- Defines `void __stack_chk_fail_local(void)` only under `HAVE_HIDDEN_VISIBILITY`.
- Uses GCC visibility attributes rather than runtime state.

## Control flow
There is no real branching at runtime. If hidden visibility support was detected at configure time, the local entry point is emitted and simply forwards to `__stack_chk_fail()`.

## Dependencies
Depends on `config.h` for `HAVE_HIDDEN_VISIBILITY` and on the canonical fail implementation in `ssp.c`.

## Integration points
This file complements `ssp.c`, which also conditionally defines a hidden local fail symbol. Its comment explains the code-generation motivation: some targets can call hidden functions more cheaply. Linker or target-specific build rules decide which object is preferred in a given configuration.

## Risks
The main maintenance risk is duplication: both this file and `ssp.c` contain a `__stack_chk_fail_local` definition under the same feature guard, so the build system must ensure they are not linked together in a conflicting way. The file itself has no defensive logic beyond that.

## Test/build signals
Successful compilation with `HAVE_HIDDEN_VISIBILITY` should export a hidden `__stack_chk_fail_local` symbol. Link-time checks are more important than runtime checks here because the body is only a trivial forwarder.
