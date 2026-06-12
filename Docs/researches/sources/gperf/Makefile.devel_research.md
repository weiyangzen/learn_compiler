# Research: sources/gperf/Makefile.devel

## Purpose
`Makefile.devel` is the maintainer-only bootstrap makefile for regenerating autotools artifacts that are intentionally omitted from version control. It is not the end-user build entry point; it orchestrates `aclocal`, `autoconf`, `autoheader`, and `automake` across the gperf tree.

## Important APIs/Data Structures
The file defines high-level targets rather than code data structures:
`all` regenerates `lib/aclocal.m4`, the configure scripts, `src/config.h.in`, `lib/config.h.in`, and `lib/Makefile.in`.
`configures` expands to top-level, `lib`, `src`, `tests`, and `doc` configure scripts.
`check-configures` syntax-checks generated shell scripts with `bash -x -n`.
`totally-clean` removes generated maintainer artifacts to force a fresh regeneration.

## Control Flow
Running `make all` fans out through ordered prerequisites: first `lib/aclocal.m4`, then each configure script, then generated headers, then `lib/Makefile.in`. The `lib/Makefile.in` rule explicitly deletes `build-aux/depcomp` and `build-aux/missing` before rerunning automake so imported helper files refresh. The clean target reverses that process by deleting the generated outputs.

## Dependencies
The rules require `/bin/sh`, `make`, `aclocal`, `autoconf`, `autoheader`, `automake`, and the source `.ac`/`.am` files under the top-level, `lib`, `src`, `tests`, and `doc` directories.

## Integration Points
`autogen.sh` eventually delegates to `make -f Makefile.devel totally-clean all`.
The generated outputs feed `configure`-time builds for the top-level project and each subdirectory.
`aclocal.m4`, `config.h.in`, and `Makefile.in` files in the listed source set are downstream artifacts of this maintainer workflow.

## Risks
This file assumes specific autotools behaviors and versions; version skew can change generated output or fail the regeneration flow.
The rules are intentionally destructive for generated artifacts, so running them in a partially prepared tree can invalidate local bootstrap state.
There is no dependency isolation; failures in one subdirectory halt the full regeneration.

## Test/Build Signals
`check-configures` is the explicit verification hook in this file.
Successful execution of `all` is itself a build-signal that the autotools toolchain and the configure inputs remain coherent.
