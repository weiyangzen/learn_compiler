# Research: sources/gcc/lt~obsolete.m4

**Purpose**

- Supplies no-op or placeholder `AC_DEFUN` definitions for obsolete Libtool macro names so `aclocal` does not pull in conflicting system copies of `libtool.m4`.
- Preserves bootstrap compatibility with older Automake/Autoconf tooling.

**Important APIs/data structures**

- Marker macro: `LTOBSOLETE_VERSION`.
- A long list of guarded legacy macro stubs, each wrapped in `m4_ifndef(..., [AC_DEFUN(...)])`.

**Control flow**

- Expansion-time only: if an obsolete macro name is not already defined, the file defines an empty compatibility stub for it.
- The unusual filename is intentional so it is included after other Libtool macro files during aclocal processing.

**Dependencies**

- Depends on GNU `m4` and Autoconf's `AC_DEFUN`.
- Works in concert with the rest of GCC's vendored Libtool macro files.

**Integration points**

- Prevents GCC bootstrap tooling from accidentally mixing GCC-local Libtool macros with unrelated system-installed ones.
- Shows up in `aclocal.m4` dependency lists for subprojects using Automake.

**Risks**

- Empty stubs can mask accidental reliance on removed macros if maintainers assume the old behavior is still active.
- The compatibility list must be curated manually; dropping a name too early can break old bootstrap environments.

**Test/build signals**

- The main signal is successful `aclocal`/`automake` regeneration without importing the wrong `libtool.m4`.
- Failures appear as missing macro definitions or unexpected system macro inclusion during bootstrap.
