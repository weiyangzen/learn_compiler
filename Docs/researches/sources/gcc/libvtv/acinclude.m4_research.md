# Research: sources/gcc/libvtv/acinclude.m4

## Purpose
`acinclude.m4` provides `libvtv`-specific Autoconf macro glue that is imported into the local `aclocal.m4`. Its main job is to stage required shared macros without forcing an installed `libtool.m4` override, and to define `LIBVTV_CONFIGURE`, which computes and exports absolute source/build directory paths used by the `libvtv` configure process.

## Important APIs/Data Structures
- `sinclude(../libtool.m4)`, `sinclude(../config/enable.m4)`, and `sinclude(../config/cet.m4)` are the macro-import surface for shared GCC/Autotools definitions.
- The `ifelse` block with `AC_SUBST(LIBTOOL)` and `AC_DEFUN([AM_PROG_LIBTOOL])` is a compatibility shim that keeps Automake satisfied without pulling the wrong `libtool.m4` into `aclocal.m4`.
- `AC_DEFUN([LIBVTV_CONFIGURE], [...])` is the file’s primary exported macro.
- Substituted path variables: `libvtv_builddir`, `libvtv_srcdir`, `toplevel_builddir`, and `toplevel_srcdir` are the key data outputs.

## Control Flow
When `aclocal` or `autoconf` processes this file, it first opportunistically includes shared macro definitions from the GCC parent directories. The compatibility `ifelse` stanza then ensures `LIBTOOL` is still substituted into generated makefiles even if the normal `AM_PROG_LIBTOOL` macro body is intentionally suppressed. When `configure.ac` invokes `LIBVTV_CONFIGURE`, the macro captures the current build directory using `${PWDCMD-pwd}`, canonicalizes `srcdir` only when it is relative, derives the parent `toplevel_*dir` paths by appending `/..`, and exports all four paths with `AC_SUBST` for later use in generated files.

## Dependencies
- Depends on sibling macro files in the GCC tree: `../libtool.m4`, `../config/enable.m4`, and `../config/cet.m4`.
- Assumes standard Autoconf primitives such as `AC_DEFUN` and `AC_SUBST` are available.
- Relies on shell variables `srcdir` and optionally `PWDCMD` being meaningful during configure execution.
- Its comments reference additional configuration state coming from other macros and `configure.host`, even though this file itself only materializes the directory subset.

## Integration Points
- Becomes part of `aclocal.m4`, so its macros are consumed indirectly by the generated `configure` script.
- Supplies the `libvtv_builddir`, `libvtv_srcdir`, `toplevel_builddir`, and `toplevel_srcdir` substitutions used later in generated build files such as `Makefile.in`.
- Aligns `libvtv` with GCC’s parent-directory macro layout rather than making the subproject fully standalone.
- The libtool compatibility shim bridges an integration edge between Automake expectations and GCC’s preference to control which `libtool.m4` is imported.

## Risks
- The path canonicalization intentionally avoids fully normalizing already-absolute paths to keep automounter setups from unmounting drives; that tradeoff can preserve environment-specific path oddities in generated output.
- Deriving top-level directories as `.../..` assumes the `libvtv` subtree sits exactly one level below the GCC top; moving the directory would require macro changes.
- The `AM_PROG_LIBTOOL` stub is a compatibility hack, so future Automake/libtool expectations could outgrow it and fail in non-obvious ways.
- Because `sinclude` is permissive, missing macro files may degrade later configure generation rather than failing immediately at the include site.

## Test/Build Signals
- The file itself is not a build rule source, but successful `configure` generation depends on `LIBVTV_CONFIGURE` expanding cleanly.
- Presence of `AC_SUBST` for the four directory variables is a signal that downstream `Makefile.in` files should expose matching `@libvtv_*@` and `@toplevel_*@` placeholders.
- The comments explicitly frame this file as “the rest of the library configury,” signaling it is an early configuration bootstrap component rather than a feature-probing macro collection.
