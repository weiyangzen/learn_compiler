# Research: sources/libabigail/tools/Makefile.am

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tools/Makefile.am`
- Purpose: Automake manifest for tool binaries and helper scripts.
- Important symbols/config: installs `abidiff`, `abilint`, `abidw`, `abicompat`, `abipkgdiff`, and `kmidiff`; builds `abisym` and `abinilint` as `noinst_PROGRAMS`; conditionally installs `fedabipkgdiff` and `abidb`; links most tools against `$(abs_top_builddir)/src/libabigail.la`; sets include paths and `-fPIC` in `AM_CXXFLAGS`.
- Dependencies/integration/risks/study notes: this file is the build-time link between the test harnesses and the actual CLI tools under test. It also shows that some tests exercise non-installed developer tools (`abisym`, `abinilint`).
