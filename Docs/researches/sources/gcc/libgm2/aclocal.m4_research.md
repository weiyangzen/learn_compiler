# Research: sources/gcc/libgm2/aclocal.m4

## Purpose
Aggregates the m4 macro definitions needed to generate libgm2’s configure script, combining Automake-provided infrastructure with project-specific macros pulled from `acinclude.m4` and GCC config directories.

## Important APIs/data structures
- Defines many standard Automake macros such as `AM_AUTOMAKE_VERSION`, `AM_SET_CURRENT_AUTOMAKE_VERSION`, `AM_PROG_AS`, `AM_AUX_DIR_EXPAND`, `AM_CONDITIONAL`, `_AM_DEPENDENCIES`, `AM_INIT_AUTOMAKE`, `AM_MAINTAINER_MODE`, `AM_MAKE_INCLUDE`, `AM_SILENT_RULES`, and `_AM_PROG_TAR`.
- Carries dependency-tracking logic (`AMDEP`, `am__fastdep*`), maintainer-mode toggles, install-strip helpers, and generated-tool wrappers.
- Top comments record the generating aclocal version and warn about autoconf version mismatch.

## Control flow
- This file participates only during autotools processing and configure generation.
- Macros are expanded by `autoconf`/`aclocal` to build `configure` and related generated files.
- Dependency macros probe compiler behavior by compiling temporary sources in scratch directories; other macros set up recursive make, maintainer behavior, silent rules, and auxiliary tool paths.

## Dependencies
- Generated automatically by `aclocal 1.15.1`.
- Pulls in Automake’s bundled m4 logic and project dependencies listed in `Makefile.in`/`configure` metadata.
- Works together with `acinclude.m4`, GCC config macros, and `configure.ac`.

## Integration points
- Serves as a generated intermediate between source m4 macros and the final `configure` script.
- `Makefile.in` refers to it in regeneration dependency lists.
- It provides the standard autotools machinery that `acinclude.m4`’s libgm2-specific macros build on top of.

## Risks
- Like other generated files, manual edits are unstable and will be overwritten.
- Version skew between the aclocal/autoconf used to generate this file and the tools used later is explicitly warned about and can produce hard-to-debug configuration failures.
- Because it is mostly generic infrastructure, local bug fixes should usually target source macros or tool versions rather than this generated output directly.

## Test/build signals
- Primary signals are successful `autoreconf`/`configure` regeneration and clean builds after macro changes.
- If configure behavior changes unexpectedly, macro traceability through this file can help locate whether the issue came from Automake infrastructure or project-specific m4 additions.
- The embedded version banners are important for reproducibility and should not drift silently.
