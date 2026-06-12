# Research: sources/icecream/autogen.sh

## Purpose

This bootstrap script prepares the Icecream autotools build system from a VCS checkout. It centralizes tool discovery and early failure messaging.

## Important APIs/data structures

The external interface is simply running the script. Internally it selects either `glibtoolize` or `libtoolize`, checks `aclocal` and `automake`, and then runs `libtoolize`, `aclocal -I m4`, `autoheader`, `automake -a -c --foreign`, and `autoconf`.

## Control flow

Execution starts in the source directory, validates the required autotools commands, warns on GNU automake 1.5, removes `autom4te*.cache`, and runs the bootstrap sequence step by step with explicit error handling.

## Dependencies

It depends on a POSIX shell, autotools, libtoolize or glibtoolize, and the `m4` macro directory referenced by `aclocal -I m4`.

## Integration points

Both `.cirrus.yml` and `.travis.yml` call this script before `configure`, so it is the canonical bootstrap entry point for the listed Icecream build files.

## Risks

The script encodes older autotools compatibility assumptions and shells out to `which`, which is acceptable but environment-sensitive. Any bootstrap failure stops the entire CI path early.

## Test/build signals

A successful run emits `configure` and refreshed auxiliary files without exiting nonzero; downstream CI and developer builds rely on that state.
