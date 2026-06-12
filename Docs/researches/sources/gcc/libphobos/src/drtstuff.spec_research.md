# Research: sources/gcc/libphobos/src/drtstuff.spec

## Purpose
This GCC specs fragment injects D runtime start and end objects into driver-managed link sequences. It is a narrow compatibility layer that makes the compiler add `drtbegin.o` and `drtend.o` around the existing startfile/endfile handling.

## Important APIs/data structures
- `%rename startfile startfile_orig` preserves the previous `startfile` spec under a new name.
- `*startfile: %(startfile_orig) drtbegin.o%s` appends the D runtime prologue object to the existing startfile expansion.
- `%rename endfile endfile_orig` does the same for `endfile`.
- `*endfile: %(endfile_orig) drtend.o%s` appends the D runtime epilogue object.

## Control flow
- GCC loads the spec fragment as part of driver configuration.
- The original `startfile` and `endfile` handlers are renamed first.
- Subsequent driver evaluations of `startfile` or `endfile` expand the original rule and then add the D runtime object with `%s`, which asks the driver to search standard startfile locations.

## Dependencies
- Depends on GCC's specs language and the existence of `drtbegin.o` and `drtend.o` in compiler-visible search paths.
- Relies on upstream definitions of `startfile` and `endfile`; if either name changes in GCC, this fragment no longer composes correctly.

## Integration points
- Integrated through the generated `libgphobos.spec` installation path in the libphobos build.
- Affects every link command that consumes this specs file, so it bridges the GDC driver and the D runtime startup objects.

## Risks
- This file assumes the original `startfile` and `endfile` specs exist and are semantically safe to extend. Driver refactors could invalidate the `%rename` strategy.
- Missing `drtbegin.o` or `drtend.o` will surface as link-time failures rather than earlier configuration errors.
- Because the fragment only appends objects, ordering constraints with other language runtimes or startup files could become platform-sensitive.

## Test/build signals
- Successful D executable links that pick up runtime startup/termination code are the main signal.
- Link failures mentioning missing `drtbegin.o`/`drtend.o` or duplicated start/end file logic would point directly at this fragment.
- The file is tiny and static; build validation depends on consuming it through the generated `libgphobos.spec` rather than on any standalone target.
