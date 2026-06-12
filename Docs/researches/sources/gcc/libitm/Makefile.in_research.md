# Research: sources/gcc/libitm/Makefile.in

## Purpose
Captures the generated automake-expanded build logic for `libitm`, turning the concise policy in `Makefile.am` into concrete recursive targets, install rules, dependency lists, and cleanup steps.

## Important APIs/Data Structures
Important make-side interfaces include expanded recursive targets such as `install-recursive`, `clean-recursive`, `distclean-recursive`, `install-toolexeclibLTLIBRARIES`, `install-nodist_toolexeclibHEADERS`, `install-info-am`, and the configured variables `libitm_la_SOURCES`, `libitm_version_script`, `libitm_version_dep`, `STAMP_GENINSRC`, and `STAMP_BUILD_INFO`.

## Control Flow
The generated file materializes all the conditional logic from `Makefile.am`: source-file lists, libtool link commands, info generation, config-header regeneration, installation/uninstallation of `libitm.la` and `libitm.spec`, recursive descent into `testsuite`, and layered `clean`, `distclean`, and `maintainer-clean` behavior. Because this is the post-automake artifact, many rules are duplicated into explicit low-level shell commands.

## Dependencies
Depends on automake/autoconf outputs such as `config.status`, `aclocal.m4`, `config.h.in`, libtool variables, and configure substitutions for compiler/linker settings and feature toggles.

## Integration Points
Build tooling consumes this file directly after configuration. It is the practical bridge from libitm source files like `aatree.cc` to actual object files, libraries, installed headers, and generated documentation.

## Risks
As a generated file, it should not be treated as the primary maintenance surface. The sheer volume of expanded rules also makes manual diffs noisy, so reviewers need to map changes back to `Makefile.am` intent. Platform-specific install and link paths are especially easy to regress here.

## Test/Build Signals
Strong build signals are visible throughout the file: `libitm_la_SOURCES` includes `aatree.cc`, recursive targets include `testsuite`, and install/clean targets show exactly how the configured build expects to operate.
