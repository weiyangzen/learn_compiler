# Research: sources/gcc/ltgcc.m4

## Purpose

`ltgcc.m4` provides a GCC-local customization of libtool's GCJ language configuration macro. Its comment states the core reason for the divergence: although the macro configures the GNU Java Compiler tag, GCC forces the probe programs to be C so libtool can complete its own build/tests before `libjava` is linkable. In practice this file feeds Autoconf/Libtool metadata generation rather than runtime behavior.

## Important APIs/data structures

- `AC_DEFUN([_LT_LANG_GCJ_CONFIG], [...])`: defines the macro consumed during configure-time expansion.
- `AC_REQUIRE([LT_PROG_GCJ])`: ensures GCJ discovery has run before this configuration body executes.
- `AC_LANG_SAVE` / `AC_LANG_RESTORE`: save and restore the current Autoconf language context around the temporary override.
- Key configuration variables assigned for the libtool tag:
  - `ac_ext=c`
  - `objext=o`
  - `_LT_TAGVAR(objext, $1)`
  - `lt_simple_compile_test_code="int some_variable = 0;"`
  - `lt_simple_link_test_code='int main(){return(0);}'`
  - `_LT_TAGVAR(compiler, $1)=$CC`
  - `_LT_TAGVAR(archive_cmds_need_lc, $1)=no`
  - `_LT_TAGVAR(old_archive_cmds, $1)=$old_archive_cmds`
- Internal libtool macros invoked in sequence:
  - `_LT_TAG_COMPILER`
  - `_LT_COMPILER_BOILERPLATE`
  - `_LT_LINKER_BOILERPLATE`
  - `_LT_CC_BASENAME`
  - `_LT_COMPILER_NO_RTTI`
  - `_LT_COMPILER_PIC`
  - `_LT_COMPILER_C_O`
  - `_LT_COMPILER_FILE_LOCKS`
  - `_LT_LINKER_SHLIBS`
  - `_LT_LINKER_HARDCODE_LIBPATH`
  - `_LT_CONFIG`

There are no runtime data structures; the “data” here is the set of Autoconf shell variables and per-tag libtool variables emitted into generated configure/libtool artifacts.

## Control flow

When `_LT_LANG_GCJ_CONFIG` is expanded, it first guarantees GCJ detection via `LT_PROG_GCJ`, then saves the existing language context. It overrides the test language to C by setting `ac_ext=c`, `objext=o`, and C snippets for compile/link probes. After forcing libtool to treat `$CC` as the effective compiler for this tag, it captures compiler and linker boilerplate and seeds tag variables.

The macro then enters a guarded block: if `compiler` is non-empty, it runs the standard libtool compiler/linker capability macros in a deliberately fixed order, a requirement emphasized by the embedded “CAVEAT EMPTOR” comment. Those macros probe PIC behavior, `-c -o` support, file locking needs, shared-library linker semantics, and hardcoded library-path handling before `_LT_CONFIG($1)` serializes the collected configuration. Finally, the macro resets the tagged compiler variable to `${GCJ-gcj}` and restores the original Autoconf language.

## Dependencies

- Autoconf primitives: `AC_DEFUN`, `AC_REQUIRE`, `AC_LANG_SAVE`, `AC_LANG_RESTORE`.
- GCC/libtool macro ecosystem: `LT_PROG_GCJ`, `_LT_TAGVAR`, `_LT_TAG_COMPILER`, `_LT_COMPILER_*`, `_LT_LINKER_*`, `_LT_CONFIG`, `_LT_CC_BASENAME`.
- Configure-time shell variables such as `CC`, `GCJ`, and `old_archive_cmds`.
- Downstream generation path that consumes these definitions when producing the final `libtool` script.

## Integration points

This macro is an integration layer between GCC's build system and libtool's generic language-tag support. It affects the generated `libtool` script for the GCJ tag, but does so using C-based probe programs to accommodate GCC's bootstrap ordering constraints. That means it integrates with:

- the Autoconf configure phase, where the macro is expanded,
- the libtool M4 framework, which supplies the probing/configuration submacros,
- GCC's bootstrap sequencing, where `libjava` is not yet usable when this configuration runs,
- and the generated `ltmain.sh`-driven `libtool` script, which later consumes the recorded tag configuration.

The final assignment `_LT_TAGVAR(compiler, $1)=${GCJ-gcj}` is especially important: probes run using `$CC`, but the stored tagged compiler identity is returned to GCJ for later user-facing libtool operations.

## Risks

- The macro relies on a subtle mismatch between probe language and target compiler tag. That is intentional here, but it also means capability conclusions may diverge from true GCJ behavior if GCJ would handle flags or linking differently from `$CC`.
- The comments explicitly warn that the order of subordinate macros is semantically significant. Refactoring without understanding libtool internals can silently break generated configuration.
- The logic assumes `$CC` is usable during the GCJ-tag configuration path. Misconfigured bootstrap environments could therefore fail in non-obvious ways.
- Because this is M4/shell metaprogramming, errors may only surface later in generated `configure` or `libtool` behavior, not at the point of source editing.

## Test/build signals

- This file is purely build-system input; success signals come from `autoconf` expansion, `configure` execution, and correct generation of a working `libtool` script for the GCJ tag.
- The comment about using C test programs is itself a build signal: the macro exists to preserve bootstrap viability before `libjava` is ready.
- `_LT_TAGVAR(archive_cmds_need_lc, $1)=no` records an assumption that GCJ-era toolchains already link libc implicitly; if that assumption were wrong, downstream link tests or generated libtool invocations would expose it.
- There are no in-file tests; practical verification is indirect through successful GCC/libjava/libtool bootstrap stages and through libtool mode operations executed under the GCJ tag.
