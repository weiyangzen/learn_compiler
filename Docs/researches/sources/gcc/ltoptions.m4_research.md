# Research: sources/gcc/ltoptions.m4

**Purpose**

- Provides Libtool option-handling macros used while generating GCC's configure scripts.
- Encodes how `LT_INIT` and `LTDL_INIT` options map to Autoconf variables, defaults, and compatibility shims.

**Important APIs/data structures**

- Option plumbing macros: `_LT_MANGLE_OPTION`, `_LT_SET_OPTION`, `_LT_IF_OPTION`, `_LT_UNLESS_OPTIONS`, `_LT_SET_OPTIONS`.
- Option-definition interface: `LT_OPTION_DEFINE`, `_LT_MANGLE_DEFUN`.
- User-facing option handlers in this file include `dlopen`, `win32-dll`, `shared`, `disable-shared`, `static`, `disable-static`, `fast-install`, `disable-fast-install`, `pic-only`, `no-pic`, and `LTDL_INIT` mode/type options.

**Control flow**

- Normalizes option names into internal macro identifiers.
- When `_LT_SET_OPTIONS` receives a space-separated option list, it dispatches to any registered handler macros and warns on unknown values.
- For `LT_INIT`, it also injects default behavior when neither side of an option pair is specified, such as enabling shared/static libraries and fast-install by default.
- Compatibility wrappers map older Autoconf macro names to the newer `LT_INIT` option model and emit obsolescence diagnostics.

**Dependencies**

- Depends on GNU `m4`, Autoconf primitives like `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_CHECK_TOOL`, and Libtool declaration helpers such as `_LT_DECL`.
- Assumes companion Libtool macro files are also included so referenced helpers resolve during aclocal/autoconf processing.

**Integration points**

- Included into generated `aclocal.m4` and used transitively by GCC configure scripts, including subdirectories like `zlib`.
- Drives build variables such as `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, and Windows DLL tool discovery.

**Risks**

- Macro expansion order matters; missing companion macros can fail late during Autoconf generation.
- Option defaults are encoded here, so local overrides in downstream configure logic may behave unexpectedly if maintainers misunderstand Libtool precedence.
- Backward-compatibility wrappers can hide obsolete configuration patterns for a long time.

**Test/build signals**

- Healthy regeneration shows these macros present in `aclocal.m4` and no unknown-option warnings from `_LT_SET_OPTION`.
- Configure-time signals include correct handling of `--enable-shared`, `--enable-static`, `--with-pic`, and Windows DLL tool detection.
- Breakage appears during `autoconf`/`automake`, not at compile time.
