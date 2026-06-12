# Research: sources/gcc/libphobos/m4/gdc.m4

## Purpose
This file adds a focused sanity-check macro that verifies the selected GDC compiler can compile a trivial D program.

## Important APIs/data structures
- Macro: `GDC_CHECK_COMPILE`.

## Control flow
- Pushes the D language, attempts to compile a trivial `main`, reports success, and aborts configure with `AC_MSG_ERROR` if compilation fails.

## Dependencies
- Depends on D language support being registered via `m4/autoconf.m4` and on `GDC`/`GDCFLAGS` being configured.

## Integration points
- Invoked through `WITH_LOCAL_DRUNTIME` near the start of `configure.ac`, making it an early guardrail for the whole build.

## Risks
- It only checks compilation, not linking or runtime behavior, so more nuanced toolchain breakage can still appear later.
- Because it is a hard failure gate, transient compiler misconfiguration stops all configuration work immediately.

## Test/build signals
- This is itself a build signal: passing it confirms the chosen GDC can at least parse and compile local D sources.
