# Research: sources/gcc/libgo/config/lt~obsolete.m4

## Purpose
`lt~obsolete.m4` is a bootstrap-compatibility shim for obsolete or relocated Libtool macro names. Its purpose is not to implement Libtool behavior directly, but to satisfy `aclocal` when it scans for historical `AC_DEFUN` macro definitions and would otherwise pull in an older system `libtool.m4`. The file prevents that accidental import by re-declaring old names locally as empty placeholders when they are not already defined.

## Important APIs/Data Structures
- `AC_DEFUN([LTOBSOLETE_VERSION], [m4_if([1])])` exists so `aclocal` can discover the file.
- The rest of the file is a flat registry of legacy macro names wrapped in:
  - `m4_ifndef([MACRO_NAME], [AC_DEFUN([MACRO_NAME])])`
- These include linker, compiler, language, ltdl, and platform helper names such as `AC_LIBTOOL_LINKER_OPTION`, `AC_PROG_EGREP`, `_LT_AC_SHELL_INIT`, `AC_LIBTOOL_SETUP`, `_LT_AC_LANG_CXX_CONFIG`, `_LT_PROG_FC`, and many others.
- The effective data structure is the list of historical macro identifiers that must remain visible to `aclocal` for compatibility.

## Control Flow
Top-level control flow is repetitive and declarative:
- For each historical macro name, `m4_ifndef` checks whether a definition already exists.
- If the macro is absent, `AC_DEFUN([NAME])` installs an empty placeholder definition.
- If the macro already exists or is later redefined by the real implementation, this file does not interfere with behavior beyond making the name visible during macro collection.
- The file ordering is intentionally significant: the filename is chosen so it is included after the main macro definitions, which minimizes the chance that these placeholders win over real implementations.

## Dependencies
- Depends on `AC_DEFUN` and `m4_ifndef`.
- Operationally depends on Automake `aclocal` behavior described in the comments: `aclocal` notices `AC_DEFUN`/`AU_DEFUN` exports but not plain `m4_define` helpers or some Autoconf-provided macro origins.
- Depends on the surrounding Libtool macro set to provide the real definitions for active macros; this file only backstops missing names.

## Integration Points
- Integrates with bootstrap tooling rather than the compiled product. Its main consumer is `aclocal` when generating local macro bundles.
- Shields the local `libgo/config` Libtool macros from being contaminated by older copies in `/usr/share/aclocal/libtool.m4`, which would happen if `aclocal` resolved names from the system installation instead of the in-tree sources.
- Supports gradual migration of macros from exported `AC_DEFUN` APIs to internal `m4_define` helpers or to Autoconf/Automake ownership without breaking older bootstrap workflows.
- The comments establish a maintenance contract: whenever a formerly exported macro name is withdrawn, it should be added here to preserve backward bootstrap compatibility.

## Risks
- The file can silently mask missing real implementations during bootstrap because empty placeholder macros satisfy name lookup but perform no work.
- The compatibility list must be kept comprehensive. If one withdrawn historical name is omitted, `aclocal` may re-import an old system `libtool.m4`, producing mixed-version macro sets and subtle configure breakage.
- Conversely, if placeholders linger after upstream assumptions change, they may obscure ordering or namespace problems until much later in the build.
- The mechanism relies on filename ordering and `aclocal` heuristics, both of which are external conventions rather than strong interfaces.

## Test/Build Signals
- Successful `aclocal` and `autoconf` runs without unexpectedly importing the system Libtool macros are the main validation signals.
- The comment history gives a maintenance signal: compatibility is targeted at pre-1.7 `aclocal` behavior, with explicit mention of `aclocal-1.6`.
- Failures would likely appear as bootstrap using the wrong `libtool.m4`, duplicate/conflicting macro definitions, or configure scripts with mixed old/new Libtool logic.
- Because the placeholders are intentionally no-ops, runtime build tests are less informative than bootstrap provenance checks and inspection of generated `aclocal.m4` / `configure` content.
