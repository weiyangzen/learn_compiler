# Research: sources/icecream/Makefile.am

## Purpose

This is the top-level Automake file for the Icecream subset. It defines the recursive build graph, distribution extras, and how test targets delegate into the dedicated tests directory.

## Important APIs/data structures

The main variables and targets are `EXTRA_DIST`, `ACLOCAL_AMFLAGS`, `AM_LIBTOOLFLAGS`, `SUBDIRS`, `dist-hook`, `test`, and `test-strict`.

## Control flow

Automake uses `SUBDIRS` to recurse through services, daemon, client, docs, wrappers, scheduler, tests, and unittests. `dist-hook` synthesizes a `ChangeLog` from git history, while `test` and `test-strict` first ensure installation and `check`, then invoke the `tests` subdirectory target explicitly.

## Dependencies

It depends on Automake, a git checkout for `dist-hook`, and the subordinate makefiles in the directories named by `SUBDIRS`.

## Integration points

It is the build root consumed by both CI files and by `autogen.sh`/`configure`. In this subset it also gives the only visible entry point that reaches `client/Makefile.am` through recursive make.

## Risks

Recursive make hides some dependency edges. `dist-hook` depends on git metadata being available, which may fail in exported source trees unless handled elsewhere.

## Test/build signals

The important signals are successful recursive builds, `test`/`test-strict` completion, and creation of a distribution tarball via `make dist`.
