# Research: sources/linux/tools/verification/rvgen/Makefile

## Purpose

The rvgen Makefile installs the Python monitor-generation tooling and templates.

## Important APIs/Data Structures

Important variables are `INSTALL`, `prefix`, `bindir`, `mandir`, `srcdir`, and `PYLIB`; important targets are `all`, `clean`, and `install`.

## Control Flow

The default build and clean targets are no-ops. `install` copies selected Python modules to the Python purelib path, installs command entry points, and recursively copies templates.

## Dependencies

It depends on Python 3 for `sysconfig`, install/cp utilities, and the listed rvgen modules/templates.

## Integration Points

It makes `rvgen` and `dot2c` available as installed tools and provides templates consumed by generator classes.

## Risks

Install paths come from the active Python interpreter and may not match packaging policy. New modules must be added manually to the install recipe.

## Test/Build Signals

Successful `make install` places modules under `$(PYLIB)/rvgen` and installs runnable `rvgen`/`dot2c` commands.
