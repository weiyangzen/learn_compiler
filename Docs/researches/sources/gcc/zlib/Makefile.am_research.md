# Research: sources/gcc/zlib/Makefile.am

**Purpose**

- Defines the Automake build for GCC's vendored zlib subdirectory.
- Chooses between building a libtool convenience library for target-library integration or a static archive for installation.

**Important APIs/data structures**

- Source manifest: `ZLIB_SOURCES`.
- Conditional targets: `noinst_LTLIBRARIES = libz_convenience.la` under `TARGET_LIBRARY`, otherwise `toolexeclib_LIBRARIES = libz.a`.
- Build flags: `AM_CFLAGS = $(CET_FLAGS)` and `libz_a_CFLAGS = $(AM_CFLAGS) $(PICFLAG)`.
- `AM_MAKEFLAGS` propagates many top-level variables explicitly into recursive multilib builds.

**Control flow**

- Automake conditionals decide whether zlib is linked as an in-tree convenience library or emitted as `libz.a`.
- Includes `../multilib.am` so standard multilib recursion targets extend the local build.
- No executable shell flow exists here; behavior is realized after Automake expands it into `Makefile.in`.

**Dependencies**

- Requires Automake/Libtool infrastructure and top-level GCC `config` macros.
- Consumes top-level variables such as `CET_FLAGS`, `PICFLAG`, and multilib settings.

**Integration points**

- Connects vendored zlib into GCC's multilib-aware build system.
- Serves as the source for the generated [Makefile.in](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/Makefile.in).

**Risks**

- The duplicated `AM_MAKEFLAGS` propagation list is easy to let drift from top-level build expectations.
- Conditional output mode means maintainers must understand whether they are changing an installed archive path or an internal convenience library path.

**Test/build signals**

- Healthy Automake generation should emit matching rules in `Makefile.in`.
- Build output should be either `libz.a` or `libz_convenience.la` depending on `TARGET_LIBRARY`.
