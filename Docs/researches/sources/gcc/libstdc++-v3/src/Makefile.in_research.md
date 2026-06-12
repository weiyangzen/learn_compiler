# Research: sources/gcc/libstdc++-v3/src/Makefile.in

## Purpose
Generated automake output for the top-level `src` build. It concretizes `Makefile.am` logic into configure-conditional assignments and executable rules used during actual builds.

## Important APIs/data structures
- Expanded conditionals such as `@GLIBCXX_HOSTED_TRUE@`, `@ENABLE_SYMVERS_*@`, and `@GLIBCXX_LDBL_*@`.
- Concrete variables `libstdc___la_SOURCES`, `libstdc___la_LIBADD`, `version_arg`, `version_dep`, `STAMP_DEBUG`, and `CLEANFILES`.
- Generated install/clean/build targets for `toolexeclib_LTLIBRARIES`.

## Control flow
- Resolves automake conditionals into shell-visible variable assignments.
- Preserves the compatibility source partitioning from `Makefile.am`, including long-double and C++0x compatibility lists.
- Emits the concrete libtool compile and link commands used to build `libstdc++.la`.
- Switches symbol-versioning output between GNU version scripts, Sun maps, Darwin export lists, or no symbol versioning.
- Provides generated install, uninstall, clean, and debug-tree rules that `make` executes directly.

## Dependencies
- Generated from `src/Makefile.am` plus configure results and `fragment.am`.
- Depends on `config.status`, libtool, and sibling convenience libraries.

## Integration points
- This is the actual makefile consumed by the build, so every listed source under `src/` reaches the compiler through rules expanded here.
- Darwin export generation still references `scripts/make_exports.pl`, and debug-tree generation mirrors subordinate makefiles.

## Risks
- Because it is generated, manual edits would be lost; research or fixes should target `Makefile.am`.
- Debugging failures at this layer can be noisy because configure substitutions obscure the cleaner source intent.
- Conditional expansions can differ significantly between hosts, so one observed `Makefile.in` path does not guarantee all configured builds behave the same way.

## Test/build signals
- Strongest signal is successful `make` execution using the generated rules.
- Regeneration dependencies for `Makefile.in` are explicit, showing that maintainer-mode rebuilds should flow from `Makefile.am` changes rather than direct edits here.
