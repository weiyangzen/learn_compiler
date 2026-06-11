# Research: sources/libabigail/configure.ac

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/configure.ac`
- Purpose: the primary Autoconf definition for libabigail: versioning, dependency checks, optional features, generated files, and summary output.
- Important configuration: library/project versions (`2.10`, SONAME triplet `9:0:0`, ABIXML `2.4`); feature toggles for rpm/deb/tar, CTF/BTF, Python3, fedabipkgdiff, abidb, big-tests, sanitizers, manuals, bash completion, Valgrind.
- Dependencies: C++14 compiler, libtool, pkg-config packages (`libelf`, `libdw`, `libxml2`, `libxxhash`, `liblzma`), optional `libctf`, `libbpf`, Python, wget, rpm/dpkg/tar, doxygen, sphinx, Valgrind.
- Integration role: defines all exported build flags/substitutions, generated scripts, installable makefiles, feature `AC_DEFINE`s, and conditional compilation knobs consumed throughout the tree.
- Risks: very large script with many platform branches; visible typo/logic hazards include `if test x$PYTHON3_INTERPRETER = xyes` which likely never matches actual interpreter paths, and `CTF_ENABLED/BTF_ENABLED` propagation complexity for `big-tests`; duplicated/manual feature probing increases maintenance burden.
- Study notes: read in phases: version metadata, feature arguments, dependency probes, Python/tool gating, sanitizer/debug flag mutation, then `AC_CONFIG_FILES`; it is the central map of how libabigail is expected to be built.
