# Research: sources/gcc/zlib/acinclude.m4

**Purpose**

- Controls how aclocal/libtool integration is handled for the zlib subdirectory inside GCC.
- Prevents unwanted `libtool.m4` import behavior while still ensuring `LIBTOOL` substitution is available in generated makefiles.

**Important APIs/data structures**

- `sinclude(../config/no-executables.m4)` and `sinclude(../libtool.m4)` pull in needed macro files if present.
- The `ifelse(yes,no,[ ... ])` block contains a deliberately disabled `AM_PROG_LIBTOOL` stub plus `AC_SUBST(LIBTOOL)`.

**Control flow**

- Mostly declarative macro-inclusion logic.
- The dead `ifelse(yes,no,...)` branch documents the intended aclocal behavior without actually expanding the stubbed `AM_PROG_LIBTOOL` definition.

**Dependencies**

- Requires GNU `m4`/Autoconf processing and nearby GCC macro files.
- Exists specifically to interact with Automake/aclocal behavior during build-system regeneration.

**Integration points**

- Feeds into `aclocal.m4` generation for the zlib subproject and appears in `Makefile.in` dependency lists.
- Helps align zlib's local build machinery with GCC's top-level libtool policies.

**Risks**

- The intent is subtle and encoded through macro tricks rather than explicit comments alone; maintainers can easily misread it.
- If aclocal/libtool behavior changes, this compatibility shim may stop having the intended effect.

**Test/build signals**

- The signal is successful `aclocal`/`automake` regeneration without importing the wrong libtool definitions.
- Failures surface during build-system bootstrap, not during zlib compilation itself.
