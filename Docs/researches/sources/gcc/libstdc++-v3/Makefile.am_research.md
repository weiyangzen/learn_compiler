# Research: sources/gcc/libstdc++-v3/Makefile.am

## Purpose
Defines the top-level automake rules for the GNU libstdc++-v3 subtree. It organizes recursive subdirectories, documentation forwarding, testsuite forwarding, ABI baseline generation, and multilib-aware flag propagation.

## Important APIs/data structures
- `SUBDIRS = include libsupc++ src $(hosted_source)` controls recursive build order.
- `hosted_source` conditionally adds `doc po testsuite python` under `GLIBCXX_HOSTED`.
- Pattern rules `check-%:` and `doc-%:` forward targets into `testsuite` and `doc`.
- Documentation stamp variables `STAMP_XML`, `STAMP_HTML`, `STAMP_MAN`, `STAMP_PDF`, and `STAMP_EPUB`.
- `AM_MAKEFLAGS` and `FLAGS_TO_PASS` propagate toolchain and install variables into recursive makes.

## Control flow
The file includes `fragment.am`, optionally expands hosted subdirectories, and defines recursive targets. Documentation rules are enabled or no-op'd through automake conditionals, with public targets like `html`, `pdf`, and `install-html` mapped to stamp targets. A dedicated `new-abi-baseline` target forwards to the testsuite. Near the end, `AM_MAKEFLAGS` captures a long list of variables to work around GNU make flag propagation issues, then `tmake_file` and `../multilib.am` are included for target-specific overrides.

## Dependencies
Depends on automake conditionals such as `GLIBCXX_HOSTED`, `BUILD_XML`, `BUILD_HTML`, `BUILD_MAN`, `BUILD_PDF`, and `BUILD_EPUB`, plus included make fragments `fragment.am`, `$(tmake_file)`, and `../multilib.am`.

## Integration points
This file is the source template from which `Makefile.in` is generated. It integrates the libstdc++ include, runtime, docs, localization, testsuite, and python components while preserving target-specific overrides and multilib recursion.

## Risks
Because the top-level rules are mostly recursive dispatch, misordered or missing subdirectories can break large portions of the library build. The forwarding targets assume the `testsuite` and `doc` directories exist when relevant, and the lengthy `AM_MAKEFLAGS` block must stay synchronized with recursive consumers.

## Test/build signals
Expected signals include `automake` generating a matching `Makefile.in`, recursive `make check-*` reaching `testsuite`, `make doc-*` reaching `doc`, and documentation targets becoming no-ops or active based on the configured build conditionals.
