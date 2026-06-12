# Research: sources/gcc/libgcobol/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f16e6851b62f_0001: lines 1-9115
- chunk_4c122bffad10_0002: lines 9116-17142
- chunk_28b72c6d43fe_0003: lines 17143-20862

## Synthesized Findings

### chunk_f16e6851b62f_0001 lines 1-9115

# Chunk Research: chunk_f16e6851b62f_0001

Source path: `sources/gcc/libgcobol/configure`  
Line range: 1-9115

## Scope and Role

This chunk is the opening half of a generated GNU Autoconf 2.69 `configure` script for the `libgcobol` package. It establishes shell portability, parses user options, defines reusable Autoconf probe helpers, validates the source/build environment, detects the C compiler and basic system headers, and begins Libtool setup for C archives/shared-library support. The chunk ends mid-probe at the start of Libtool's C compiler tag logic, while checking whether the compiler supports `-fno-rtti -fno-exceptions`.

Most logic is generated infrastructure rather than hand-written libgcobol runtime code. The libgcobol-specific signals visible here are package identity, exposed configure options, output substitution variables, early `--enable-libgcobol` handling, and prepared probes for headers/functions used later in the file.

## APIs and Entry Points

The script itself is the top-level command-line API. It accepts standard Autoconf options such as `--help`, `--version`, `--prefix`, `--srcdir`, `--build`, `--host`, `--target`, cache/site options, program-transform options, installation directories, and variable assignments such as `CC=...`, `CFLAGS=...`, `CPPFLAGS=...`, `LDFLAGS=...`, `LIBS=...`.

Package-specific or build-system options advertised or registered in this chunk include:

- `--enable-libgcobol`, captured into `enable_libgcobol` and reported, but not converted into `BUILD_LIBGCOBOL_TRUE/FALSE` in this chunk.
- `--enable-version-specific-runtime-libs`, parsed into `version_specific_libs` with default `no`.
- `--enable-multilib`, defaulting to `yes`.
- `--enable-maintainer-mode`, affecting `MAINTAINER_MODE_TRUE`, `MAINTAINER_MODE_FALSE`, and `MAINT`.
- `--enable-silent-rules`, controlling `AM_DEFAULT_VERBOSITY`, `AM_V`, and `AM_DEFAULT_V`.
- `--enable-dependency-tracking`, controlling Automake dependency variables such as `AMDEP_TRUE/FALSE`, `am_depcomp`, and `CCDEPMODE`.
- Libtool options `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, and `--enable-libtool-lock`.
- Later-file options are registered but not implemented in this chunk: `--with-toolexeclibdir`, `--disable-rpath`, `--with-libiconv-*`, `--with-target-libxml2*`, `--enable-libquadmath`, and `--with-gcc-major-version-only`.

Reusable shell/helper APIs defined in this chunk:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` implement portable shell primitives used throughout the generated script.
- C probe helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_try_link`, and `ac_fn_c_check_func`.
- C++ probe helpers: `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_check_header_mongrel`, `ac_fn_cxx_compute_int`, `ac_fn_cxx_check_header_compile`, `ac_fn_cxx_check_decl`, `ac_fn_cxx_check_func`, and `ac_fn_cxx_check_member`.
- Libtool-local helpers: `func_fallback_echo` and `func_echo_all`.

## Control Flow

Startup first forces Bourne-compatible behavior, chooses safe echo/printf behavior, determines `PATH_SEPARATOR`, sanitizes `IFS`, finds the running script path, unsets environment variables known to interfere with shell execution, sets locale variables to `C`, and optionally re-executes under a better `CONFIG_SHELL`. If no usable shell exists, it exits early with a diagnostic.

Autoconf then defines portable shell functions and discovers basic shell utilities such as `expr`, `basename`, `dirname`, symlink support, and `mkdir -p`. It records package identity (`PACKAGE_TARNAME=libgcobol`) and large substitution/option lists that drive later `config.status` output.

The command-line parser walks every argument, supports abbreviated long options, handles `--enable-*` and `--with-*` by mapping them to shell variables, records unrecognized options unless option checking is disabled, and supports `VAR=value` assignments. After parsing, it validates absolute directory options and establishes early `build`, `host`, and `target` aliases. Help/version paths print generated usage text and exit before running probes.

The main body installs traps that dump configuration state to `config.log`, initializes `confdefs.h`, loads `CONFIG_SITE` and cache files, appends planned header/function checks for later use, validates that precious cached variables have not changed, and locates GCC auxiliary scripts (`install-sh`, `config.guess`, `config.sub`).

Canonical system detection uses `config.guess` and `config.sub` to derive `build`, `host`, and `target`, then splits those triplets into CPU/vendor/OS variables. Multilib state and `cross_compiling` are adjusted before Automake probes run.

Automake setup validates install tools, source-tree sanity, timestamps, nested make variables, dependency include style, `cygpath`, `missing`, tar helpers, and whether `rm -f` can run with no operands. It then parses `--enable-libgcobol` and `--enable-version-specific-runtime-libs`, saves `ORIGINAL_LD_FOR_MULTILIBS`, and configures dependency tracking.

Compiler setup searches for a C compiler using target-prefixed names first (`${host_alias}-gcc`, `${host_alias}-cc`) and then unprefixed `gcc`, `cc`, and `cl.exe`. It verifies compile/link/run behavior, derives `EXEEXT` and `OBJEXT`, detects GNU C behavior, dependency mode, C preprocessor command, `grep`/`egrep` capability, ANSI C headers, core POSIX/ANSI headers, Minix/extension macros, and archiver/nm/ranlib tools.

Libtool setup begins around line 5616. It warns about whitespace in the build path, records Libtool version metadata, chooses robust `ECHO`/`SED`/`FGREP`, locates `ld`, determines whether it is GNU ld, locates BSD-compatible `nm` or MS `dumpbin`, checks name-lister output format, computes command-line length limits, chooses shell/list transformation helpers, sets reload commands, locates `objdump`, determines dependency-library recognition rules by `host_os`, detects Clang/LTO archive plugin options, and wraps `AR`/`RANLIB` with `--plugin` when supported.

The chunk continues with static archive commands, symbol extraction pipeline validation, libtool locking, ABI-specific linker flag adjustment for HP-UX/IRIX/Linux/Solaris/SCO, Darwin tool and linker feature checks, `dlfcn.h` detection, Libtool shared/static/PIC/fast-install option defaults, object directory selection, and initial C tag setup. It ends before the C tag's platform-specific PIC, shared library, hardcode, and archive command tables are completed.

## State and Outputs

Key persistent or cross-section variables initialized or mutated in this chunk include:

- Package and output identity: `PACKAGE_NAME`, `PACKAGE_TARNAME`, `PACKAGE_VERSION`, `PACKAGE`, `VERSION`, `ac_config_headers=config.h`, `ac_config_commands` containing at least `default-1` and `depfiles`.
- Configuration paths and triplets: `srcdir`, `ac_aux_dir`, `build`, `host`, `target`, `build_cpu/vendor/os`, `host_cpu/vendor/os`, `target_cpu/vendor/os`, `build_noncanonical`, `host_noncanonical`, `target_noncanonical`, `multi_basedir`.
- Compiler and toolchain state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `EXEEXT`, `OBJEXT`, `GCC`, `gcc_no_link`, `cross_compiling`, `CCDEPMODE`, `AR`, `AR_FLAGS`, `NM`, `RANLIB`, `STRIP`, `LD`, `OBJDUMP`, `DUMPBIN`, `LLVM_CONFIG`.
- Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `DEPDIR`, `AMDEP_TRUE/FALSE`, `am__fastdepCC_TRUE/FALSE`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `macro_version`, `macro_revision`, `lt_cv_prog_gnu_ld`, `lt_cv_deplibs_check_method`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `lt_cv_sys_global_symbol_pipe`, `lt_cv_sys_global_symbol_to_cdecl`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, `can_build_shared`, `libext`.
- Generated preprocessor defines added to `confdefs.h`: package defines, `STDC_HEADERS`, per-header `HAVE_*` macros for detected basic headers, Minix/extension macros, `HAVE_DLFCN_H`, and `LT_OBJDIR`.

The chunk creates and removes many temporary files and directories: `conftest.*`, `confdefs.h`, `confinc`, `confmf`, `conftest.dir`, `.tst`, `.libs`, `conftest.make`, temporary archives/libraries, and Libtool test objects. These are build-directory side effects of configure probing.

## Dependencies

External scripts required in or before this chunk:

- `install-sh`, `install.sh`, or `shtool` in `srcdir`, `srcdir/..`, or `srcdir/../..`.
- `config.guess` and `config.sub` under the selected auxiliary directory.
- `depcomp`, `missing`, and `ltmain.sh` under the auxiliary directory for Automake/Libtool behavior.

External programs probed or used include POSIX shell, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `rm`, `mkdir`, `ln`, `expr`, `basename`, `dirname`, `hostname` or `uname`, C compiler/preprocessor/linker, `ar`, `nm`, `ranlib`, `strip`, `ld`, `objdump`, optional `dumpbin`, optional `llvm-config`, optional Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`), and optional `file`.

The chunk depends heavily on `host_os`, `host_cpu`, `host_vendor`, `build_os`, `GCC`, `ac_tool_prefix`, and user-supplied environment variables to select tool names and platform-specific code paths.

## Risks and Edge Cases

The file is generated; direct edits to this script are fragile because regeneration from Autoconf/Automake/Libtool inputs can overwrite them. Behavioral changes should usually be made in the corresponding `configure.ac`/M4 inputs, but those are outside this chunk.

`enable_libgcobol` is accepted and echoed without defaulting or validation in this chunk. The actual build/no-build decision is unresolved here and must be checked in a later chunk where `BUILD_LIBGCOBOL_TRUE/FALSE` is assigned.

The script deliberately aborts for several environment issues: inadequate shell, missing source marker `Makefile.am`, missing auxiliary scripts, invalid canonical triplets, changed precious cache variables, unsafe source/build paths, broken `rm`, no acceptable C compiler, failed C preprocessor sanity check, inability to link/run when not cross-compiling, and missing required `ar` in LTO plugin sections.

Cross-compilation changes probe behavior. Some run tests are skipped or transformed into compile-time checks; when linking is unavailable, `gcc_no_link=yes` makes later link-dependent function checks fatal. This is particularly relevant because C++ and libgcobol-specific probes occur after this chunk.

Tool detection uses repeated `PATH` searches and accepts unprefixed host tools with warnings when cross-compiling. That can produce mixed toolchains if `ac_tool_prefix` tools are incomplete.

Several tests generate and execute local binaries or link shared libraries. Build directories with whitespace are warned as problematic for Libtool, and unsafe characters in `pwd` or `srcdir` are rejected.

Libtool dependency recognition and symbol extraction are platform-pattern-heavy. Unknown or misdetected `host_os`, nonstandard `nm` output, or broken `file`/`objdump` behavior can cause shared library dependency handling or symbol preloading to degrade.

The chunk ends inside a conditional/probe block. Any research of final Libtool behavior must continue with the next chunk before concluding PIC flags, archive command generation, shared library rules, hardcode policy, or C tag completion.

## Unresolved Cross-Chunk References

The output substitution list includes many variables not assigned in this chunk, including `BUILD_LIBGCOBOL_TRUE/FALSE`, `LIBGCOBOL_VERSION`, `extra_ldflags_libgcobol`, `LIBXML2_CPPFLAGS`, `LIBXML2_LIBS`, `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, `USE_IEC_60559`, `get_gcc_base_ver`, and `SPEC_LIBGCOBOL_DEPS`. Their actual values and decisions are later-file responsibilities.

Registered but unresolved option handlers include `--with-toolexeclibdir`, `--disable-rpath`, libiconv options, target libxml2 options, `--enable-libquadmath`, and `--with-gcc-major-version-only`.

The header/function lists appended at lines 2857-2872 are not consumed in this chunk. Later chunks must determine how `floatingpoint.h`, `ieeefp.h`, `fenv.h`, `fptrap.h`, `complex.h`, `errno.h`, `getprogname`, `random_r`, `strfrom*`, and `strtof128` influence `config.h` and libgcobol build logic.

The C++ compiler is not selected in this chunk despite C++ probe helper definitions. Later chunks must cover `CXX`, `CXXCPP`, C++ dependency mode, C++ Libtool tag setup, and all libgcobol-specific C++ feature probes.

Libtool C tag setup is incomplete at the line-range boundary. The next chunk must resolve `lt_cv_prog_compiler_rtti_exceptions`, `lt_prog_compiler_pic`, shared/static archive commands, hardcode behavior, runtime library path decisions, and final libtool script generation inputs.


### chunk_4c122bffad10_0002 lines 9116-17142

# Chunk Research: chunk_4c122bffad10_0002

Source path: `sources/gcc/libgcobol/configure`  
Line range: 9116-17142

## Scope

This chunk covers a large generated-autoconf/libtool section for `libgcobol`. It starts in the middle of the initial C libtool probe, completes C shared-library and dynamic-linker configuration, performs project-level math library and Darwin rpath checks, discovers and validates the C++ compiler, builds the C++ libtool tag, calculates GCC runtime install directories, and begins the gnulib/gettext-style iconv detection path.

## APIs and Entry Points

- The visible code is shell configure logic, not a callable application API. Its externally visible interface is the `configure` script options and generated substitutions/definitions consumed by later Makefile and config generation.
- Libtool-facing state for C is established through variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `export_symbols_cmds`, `dynamic_linker`, `library_names_spec`, `shrext_cmds`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `enable_shared`, `enable_static`, and `enable_fast_install`.
- The `libtool` config command is registered by appending `libtool` to `ac_config_commands`.
- Project-level substitutions include `LIBM`, `ENABLE_DARWIN_AT_RPATH_TRUE`, `ENABLE_DARWIN_AT_RPATH_FALSE`, `CXX`, `CXXFLAGS`, `CXXCPP`, `CXXDEPMODE`, `am__fastdepCXX_TRUE`, `am__fastdepCXX_FALSE`, `toolexecdir`, `toolexeclibdir`, `LIBICONV`, `LTLIBICONV`, and `INCICONV`.
- Generated config definitions visible in this chunk include `HAVE_ICONV` when iconv is found and passes the working-iconv test, plus the opening of the `ICONV_CONST` definition at the chunk end.
- User/configure options handled in this range include `--enable-darwin-at-rpath`, `--with-gnu-ld`, `--with-toolexeclibdir`, `--enable-rpath`, `--with-libiconv-prefix`, and `--with-libiconv-type`.

## Control Flow

The chunk opens by completing a C compiler probe for `-fno-rtti -fno-exceptions`, then establishes C PIC, static, and linker-wrapper flags from `host_os`, `host_cpu`, `GCC`, and `cc_basename`. It compiles small conftests to verify the selected PIC flag, links with the static flag to validate static linking, and tests `-c -o` support twice through the standard libtool generated path. If `-c -o` is unavailable and hard-link locking cannot be trusted, it warns that parallel make may be unsafe and sets `need_locks=warn`; otherwise it disables locks.

The C shared-library block initializes libtool variables to conservative defaults, then branches first on GNU-ld interface usage and then on target OS. Each target branch populates shared-library creation commands, export-symbol commands, hardcoding policy, undefined-symbol policy, whole-archive support, module commands, runtime path variables, and special postinstall behavior. It has substantial host-specific branches for AIX, Darwin, GNU/Linux, Solaris, HP-UX, IRIX, Windows-family hosts, OpenBSD, SCO/UnixWare, VxWorks, and others. Several branches run link tests, inspect linker help text, inspect `dump -H` output on AIX, or parse `LD -v` output to decide whether shared libraries are reliable.

After C shared-library command synthesis, the script decides whether explicit `-lc` is needed by compiling a conftest and evaluating the generated archive command under verbose flags, checking for ` -lc ` in the command output. Dynamic-linker characteristics are then calculated per host, including library naming schemes, soname patterns, extension commands, loader environment variables, install/finalization commands, library search paths, and whether the dynamic loader path overrides embedded runpaths. On Linux-like hosts it can link a conftest with an artificial `$libdir`, use `objdump -p` to detect `RUNPATH`, and parse `/etc/ld.so.conf` includes into the default runtime search path.

The hardcode decision maps the gathered C linker capabilities into `hardcode_action` (`relink`, `immediate`, or `unsupported`) and can adjust `enable_fast_install`. If `enable_dlopen` is active, the script selects a runtime loading API (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) through OS cases and link checks, then optionally builds and runs programs that call `dlopen(0, ...)` to detect self-dlopen and static self-dlopen support. Cross builds record `cross` rather than executing test programs.

The script next selects strip commands for libraries, reports final shared/static library build decisions, restores C compiler variables, registers libtool generation, and forces `enable_dlopen=yes`. It computes `LIBM` by host, avoiding libm where not needed and probing `_mwvalidcheckl` in `-lmw` plus `cos` in `-lm` on NCR SysV, or just `cos` in `-lm` elsewhere. Darwin rpath automake conditionals are set from `enable_darwin_at_rpath`.

The visible C++ path switches `ac_ext` and compiler commands to C++, discovers `CXX` from prefixed and unprefixed compiler names, reports compiler versions, tests whether the compiler is GNU C++, and establishes default `CXXFLAGS` based on `-g` support and `GXX`. Automake dependency tracking is tested by running `depcomp` in a temporary directory over candidate depmodes and validating generated `.Po` contents. The C++ preprocessor is then discovered and sanity-checked with valid and invalid header tests; failure aborts configure.

For the C++ libtool tag, the script initializes `*_CXX` variants of the C libtool variables, temporarily swaps `CC` to the C++ compiler, finds the linker used by C++, and builds extensive host/compiler-specific shared-library commands. It parses verbose C++ link output to identify `predep_objects_CXX`, `postdep_objects_CXX`, `predeps_CXX`, `postdeps_CXX`, and `compiler_lib_search_path_CXX`, with overrides for Interix, Linux/Sun C++, and Solaris/Sun C++. It then repeats the PIC, static, `-c -o`, export-symbol, explicit-`-lc`, dynamic-linker, and hardcode-action checks for the C++ tag, storing C++-specific state such as `archive_cmds_CXX`, `lt_prog_compiler_pic_CXX`, `hardcode_action_CXX`, and `with_gnu_ld_CXX`, then restores the saved C compiler/linker state.

After libtool C++ setup, `--with-toolexeclibdir` is normalized and the script computes `toolexecdir` and `toolexeclibdir` from `version_specific_libs`, `with_cross_host`, `target_noncanonical`, `gcc_version`, `MULTISUBDIR`, and `$CC -print-multi-os-directory`.

The iconv block normalizes final prefix/exec-prefix, discovers GNU ld details for `config.rpath`, runs `$ac_aux_dir/config.rpath` to populate rpath variables, and handles `--enable-rpath`, `--with-libiconv-prefix`, and `--with-libiconv-type`. It searches for `libiconv` as shared or static according to `lib_type`, additional prefix directories, `LDFLAGS`, existing libtool flags, `.la` dependency libraries, and hardcode/rpath capabilities. It assembles `LIBICONV`, `LTLIBICONV`, `INCICONV`, and rpath lists while avoiding duplicate flags. Finally it temporarily augments `CPPFLAGS`, checks whether iconv links without or with `LIBICONV`, runs a working-iconv test when possible, defines `HAVE_ICONV` on success, and compiles a POSIX-signature check to decide whether `ICONV_CONST` should be empty or `const`. The chunk ends while emitting `#define ICONV_CONST $iconv_arg1`.

## State and Data

- C libtool state includes compiler flags (`lt_prog_compiler_no_builtin_flag`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`), capability caches (`lt_cv_prog_compiler_*`, `lt_cv_archive_cmds_need_lc`, `lt_cv_dlopen*`, `lt_cv_shlibpath_overrides_runpath`), and generated command templates (`archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`).
- C++ libtool mirrors much of the C state with `_CXX` suffixes and also tracks language-specific dependency objects/libraries (`predep_objects_CXX`, `postdep_objects_CXX`, `predeps_CXX`, `postdeps_CXX`, `compiler_lib_search_dirs_CXX`).
- Global configure state is intentionally mutated and restored around probes: `CC`, `CXX`, `LD`, `GCC`, `GXX`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `prefix`, `exec_prefix`, `libdir`, and `with_gnu_ld`.
- Host identity variables (`host`, `host_os`, `host_cpu`, `host_vendor`, `host_alias`, `target_noncanonical`) drive most case decisions.
- Build-policy state includes `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `enable_darwin_at_rpath`, `enable_rpath`, `need_locks`, `can_build_shared`, `hardcode_action`, and `hardcode_action_CXX`.
- Iconv state is accumulated in `LIBICONV`, `LTLIBICONV`, `INCICONV`, `rpathdirs`, `ltrpathdirs`, `names_already_handled`, `names_next_round`, `am_cv_func_iconv`, `am_cv_lib_iconv`, `am_cv_func_iconv_works`, `gl_cv_iconv_nonconst`, and `iconv_arg1`.

## Dependencies

- This section depends on autoconf helper functions and variables defined earlier, including `as_fn_error`, `as_fn_executable_p`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_run`, `ac_fn_c_check_func`, `confdefs.h`, `ac_aux_dir`, `am_depcomp`, and many `ac_cv_*` cache variables.
- It uses external tools heavily: `$CC`, `$CXX`, `$CPP`, `$CXXCPP`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `awk`, `sort`, `uniq`, `diff`, `strings`, `dump`, `objformat`, `ldconfig`, `ln`, `mkdir`, and `rm`.
- Libtool helper variables and shell functions from earlier generated code are referenced in command templates, including `func_echo_all`, `$global_symbol_pipe`, `$lt_NL2SP`, `$Xsed`, `$install_prog`, `$striplib`, `$output_objdir`, `$convenience`, and `$dependency_libs`.
- The Darwin branches depend on `_lt_dar_allow_undefined`, `_lt_dsymutil`, `_lt_dar_export_syms`, `lt_cv_ld_force_load`, `lt_cv_apple_cc_single_mod`, `MACOSX_DEPLOYMENT_TARGET`, and the `--enable-darwin-at-rpath` policy established across earlier and current code.
- The iconv/rpath path depends on `$ac_aux_dir/config.rpath`, `.la` files with `dependency_libs`, final install prefix expansion, and platform hardcode variables computed by libtool/config.rpath.

## Risks and Edge Cases

- The chunk is generated shell with many mutable global variables. Reordering probes can corrupt later tests because several blocks temporarily overwrite `CC`, `LD`, `GCC`, `LIBS`, `LDFLAGS`, `CPPFLAGS`, `prefix`, `exec_prefix`, and `libdir`.
- Several checks compile or link conftests and explicitly abort when `gcc_no_link=yes`; this matters for GCC bootstrap phases where executable linking is intentionally disabled.
- Host-specific linker command templates embed complex quoting and delayed variable expansion. Small quoting changes can alter generated libtool behavior rather than just configure-time behavior.
- The `-c -o` checks and hard-link lock fallback affect parallel build safety. If misdetected, `make -j` can race object output on compilers without reliable `-c -o`.
- Shared-library support can be disabled by linker-version heuristics on AIX, Solaris, SCO, old Linux formats, and unknown hosts. These decisions propagate into `can_build_shared`, `enable_shared`, and fast-install policy.
- Dynamic-loader tests may execute compiled binaries unless cross-compiling. Cross builds record guesses for self-dlopen and iconv behavior, so target correctness depends on conservative host cases.
- Linux runtime path detection reads `/etc/ld.so.conf` and included files from the build host. That is fragile for cross builds or containerized build environments and can influence generated library search paths.
- The iconv search can source `.la` files and recursively process dependency libraries. Bad or stale `.la` metadata can inject incorrect `-L`, `-R`, or library flags into `LIBICONV`/`LTLIBICONV`.
- The working-iconv runtime test encodes known AIX, Solaris, and HP-UX bugs and skips direct execution while cross-compiling, where it guesses based on host OS. Incorrect guesses can leave `HAVE_ICONV` enabled for a broken implementation.
- The chunk ends before the `ICONV_CONST` heredoc is closed, so the visible write is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- Lines before 9116 contain the setup for this libtool probe, including the start of the RTTI/exceptions check, baseline compiler/linker boilerplate variables, and earlier tool discovery.
- Later lines after 17142 complete the `ICONV_CONST` definition and likely continue with additional header, type, function, library, and output-file substitutions.
- The final `libtool` file generation registered here is performed by later `config.status` command handling, not visible in this chunk.
- The generated Makefile substitutions that consume `LIBM`, `LIBICONV`, `LTLIBICONV`, C++ depmode variables, `toolexeclibdir`, and libtool tags are outside this range.
- The source `configure.ac`/m4 macros that generated this shell are not visible here; they are needed to understand which edits should be made manually versus regenerated.


### chunk_28b72c6d43fe_0003 lines 17143-20862

# Chunk Research: chunk_28b72c6d43fe_0003

Source path: `sources/gcc/libgcobol/configure`  
Line range: 17143-20862

## Scope Notes

This chunk is the final tail of the generated `libgcobol` configure script. It starts immediately after the iconv probe body and continues through libgcobol-specific feature checks, final substitution setup, cache writing, Automake conditional validation, full `config.status` generation, `Makefile`/`libgcobol.spec`/`config.h` instantiation machinery, dependency-file command generation, libtool script generation, and the final invocation of `config.status`.

The code is mostly generated Autoconf/Automake/Libtool shell, but the first third contains project-specific configuration policy for whether libgcobol is buildable and which runtime dependencies are exposed through generated headers, Makefiles, and the GCC spec file.

## APIs And Configuration Surface

- `HAVE_MALLOC_H` is emitted after a `malloc.h` header check.
- `SIZEOF_VOID_P` is computed with `ac_fn_cxx_compute_int` and emitted into `confdefs.h`.
- `${srcdir}/configure.tgt` is sourced to set `LIBGCOBOL_SUPPORTED`, then `use_libgcobol` is derived from `LIBGCOBOL_SUPPORTED` and `enable_libgcobol`.
- `BUILD_LIBGCOBOL_TRUE` and `BUILD_LIBGCOBOL_FALSE` are the Automake conditional outputs. They enable libgcobol build/install rules only when the target is supported/enabled and `__int128` is usable.
- `LIBGCOBOL_VERSION=2:0:0` is the libtool soname version substituted into generated build files.
- `extra_ldflags_libgcobol` is set to `-Wl,-U,___cobol_main` on Darwin hosts and empty elsewhere.
- `$ac_header_list` and `$ac_func_list` drive generated checks that define `HAVE_<header>` and `HAVE_<function>` macros. The concrete list values are initialized earlier in the file.
- `HAVE_DECL_PROGRAM_INVOCATION_SHORT_NAME` is defined from a declaration probe using `_GNU_SOURCE` and `<errno.h>` when `HAVE_ERRNO_H` is available.
- `LIBXML2_CPPFLAGS` and `LIBXML2_LIBS` are configured from either defaults (`-I /usr/include/libxml2`, `-lxml2`) or `--with-target-libxml2*` multilib-aware options.
- `HAVE_CLOCK_GETTIME` may be defined and `LIBS` may gain `-lrt` after a targeted `clock_gettime` check.
- `USE_IEC_60559`, `USE_QUADMATH`, and `HAVE_FLOAT128` are emitted based on libc Float128 support, `_Float128` compiler support, `--enable-libquadmath`, and libquadmath fallback policy.
- `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, and `LIBQUADINCLUDE` are produced for `libgcobol.spec` and `Makefile` substitution.
- `HAVE_STRUCT_TM_TM_ZONE` is emitted if `struct tm` has `tm_zone`.
- `SPEC_LIBGCOBOL_DEPS="$LIBS"` captures the accumulated link dependencies for the generated `libgcobol.spec`.
- `ac_config_files` is extended with `Makefile libgcobol.spec`; `config.h`, `default-1`, `depfiles`, and `libtool` were registered earlier and are handled in this generated tail.

## Control Flow

The chunk first completes iconv summary selection, then performs final feature checks:

- `malloc.h` is checked and conditionally defined.
- `sizeof(void *)` is computed; failure is fatal when `void *` exists but its size cannot be computed.
- `configure.tgt` is sourced, then a `case` statement turns target support plus `--enable-libgcobol` into `use_libgcobol`.
- `__int128` support is tested by compiling only under `gcc_no_link=yes`, or by linking otherwise. The result gates `BUILD_LIBGCOBOL`.
- `malloc` and `clock_gettime` are searched in libc/extra libraries before other dependency additions alter `LIBS`.
- Project-level substitution state is set: soname version, Darwin-specific undefined-symbol allowance, header/function probes, and program-name declaration support.
- `sinf128` and `cacosf128` are searched in libc/libm. Together with earlier `strtof128` and `strfromf128` probes, these determine `have_iec_60559_libc_support`.
- libxml2 handling runs only when libgcobol is enabled and `__int128` works. It either chooses defaults or parses comma-separated multilib mappings from the `--with-target-libxml2*` options.
- A second `clock_gettime`/`-lrt` check forces `ac_cv_func_clock_gettime=no` first, then adds `-lrt` and `HAVE_CLOCK_GETTIME` only if the explicit library check succeeds.
- libquadmath policy is derived. If disabled and libc Float128 support is sufficient, only `USE_IEC_60559` is defined. Otherwise `_Float128` is tested and either IEC 60559 libc support or libquadmath is selected.
- When libquadmath is selected, the script probes linker `--as-needed` or Solaris `-zignore` support, inspects `$CXX -static-libgcobol -###` output to shape `LQUADMATH` for static-linking specs, and prefers a sibling `../libquadmath/libquadmath.la` when present.
- `struct tm.tm_zone`, multilib argument propagation, GCC base-version mode, `SPEC_LIBGCOBOL_DEPS`, and configured file targets are finalized.

After line 18198 the flow is generic generated Autoconf output:

- Write `confcache`, filtering cache variables containing newlines and atomically updating `$cache_file` when possible.
- Normalize `prefix`, `exec_prefix`, `LIBOBJS`, and `LTLIBOBJS`.
- Validate required Automake conditionals, including `BUILD_LIBGCOBOL`.
- Create `config.status` as an executable shell script with M4sh initialization, option parsing, recheck support, and log setup.
- Embed initial commands and large sets of Libtool variables into `config.status`, with delayed quoting for single-eval and double-eval shell fragments.
- Map config targets: `config.h`, `default-1`, `depfiles`, `libtool`, `Makefile`, and `libgcobol.spec`.
- Build substitution AWK scripts for `CONFIG_FILES` and a `defines.awk` script from `confdefs.h` for `CONFIG_HEADERS`.
- Instantiate files by resolving input paths, computing source/build directory variables, applying substitutions, handling `datarootdir` compatibility warnings, and atomically replacing outputs.
- Generate config headers and timestamp files such as `stamp-h1`.
- Execute `default-1` by sourcing `${multi_basedir}/config-ml.in` only when `Makefile` was rebuilt.
- Execute `depfiles` by scanning generated Automake Makefiles and creating missing dependency include files as `# dummy`.
- Execute `libtool` by writing `${ofile}T`, embedding the base Libtool configuration, splicing in `ltmain.sh`, choosing optimized or portable helper functions based on shell capabilities, installing the finished `$ofile`, and appending a `CXX` tag configuration.
- Exit `config.status`, restore cleanup state, optionally run `config.status`, and finally warn about unrecognized configure options.

## State And Side Effects

- `confdefs.h` is appended throughout this range with C preprocessor definitions consumed later by generated `config.h`.
- `LIBS` is mutated by successful library searches for `malloc`, `clock_gettime`, Float128 math functions, and possibly `-lrt`. This accumulated value feeds both build linking and `SPEC_LIBGCOBOL_DEPS`.
- `LDFLAGS` and `ac_cxx_werror_flag` are temporarily modified during the `--as-needed` probe, then restored.
- Temporary files include `conftest.*`, `conftest.cmd`, `confcache`, `conf$$subs.*`, and a generated `./confXXXXXX` config-status temporary directory.
- `config.status` is generated, chmodded executable, and then invoked unless `no_create=yes`.
- Generated outputs include `Makefile`, `libgcobol.spec`, `config.h`, dependency stub files under Automake dependency directories, and the `libtool` script named by `ofile`.
- The script writes to `config.log`, temporarily redirects fd 5 to `/dev/null` while running `config.status`, then reopens it.
- Shell traps remove temporary config-status directories and unfinished libtool temp files unless debug mode is enabled.

## Dependencies

- Autoconf helper functions and variables defined earlier: `ac_fn_cxx_check_header_mongrel`, `ac_fn_cxx_compute_int`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_check_header_compile`, `ac_fn_cxx_check_decl`, `ac_fn_cxx_check_func`, `ac_fn_cxx_check_member`, `as_fn_error`, `as_fn_append`, quoting variables, and compiler/linker state.
- Earlier option parsing initializes `enable_libgcobol`, `enable_libquadmath`, `with_target_libxml2`, `with_target_libxml2_include`, `with_target_libxml2_lib`, `multilib`, `with_gcc_major_version_only`, `gcc_no_link`, `host`, `host_os`, `srcdir`, and many tool variables.
- `${srcdir}/configure.tgt` is required for `LIBGCOBOL_SUPPORTED`.
- `$CC` must support `--print-multi-directory` for multilib-aware libxml2 path selection.
- `$CXX` is used for language/link probes and for inspecting `-static-libgcobol -###` behavior.
- `../libquadmath/libquadmath.la` is optionally consumed to prefer an in-tree libquadmath build.
- `Makefile.in`, `libgcobol.spec.in`, `config.h.in`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh` are required by `config.status`.
- External utilities include `sed`, `awk`, `grep`, `sort`, `diff`, `mv`, `cp`, `chmod`, `mkdir`, `mktemp`, `tr`, `expr`, and shell builtins.

## Risks And Edge Cases

- libgcobol is silently disabled when `configure.tgt` does not set support or when `__int128` fails, unless the user explicitly requested `--enable-libgcobol=yes`, in which case the target support part can be overridden but `__int128` still gates `BUILD_LIBGCOBOL`.
- The default libxml2 path uses `LIBXML2_CPPFLAGS="-I /usr/include/libxml2"` with a space after `-I`; consumers must tolerate that spelling.
- libxml2 option parsing depends on exact multilib directory names from `$CC --print-multi-directory`; missing mappings are fatal. The include-option parser also uses a `fallback` variable for unmapped non-keyed include paths, and this variable is not reset inside the loop in this chunk.
- The second `clock_gettime` block resets `ac_cv_func_clock_gettime=no`, so earlier function-probe state is intentionally overridden before the explicit `-lrt` check.
- Float128 selection has several coupled states: libc IEC support, `_Float128` compiler syntax, `__float128`, long-double-as-quad exclusion, user `--enable-libquadmath`, linker as-needed support, and in-tree libquadmath availability. A mismatch can produce incorrect `USE_IEC_60559`/`USE_QUADMATH` definitions or wrong spec-file link behavior.
- The `_Float128` probe rejects targets where `long double` is already IEEE quad, treating libquadmath as unnecessary. Other chunks must show how the runtime handles that case.
- `LQUADMATH` static-link spec construction is based on parsing driver diagnostic output with `grep`; compiler formatting changes could leave it at plain `-lquadmath`.
- Generated `config.status` has the usual Autoconf quoting and path risks. Values with newlines are stripped from cache output, and many substitution variables are shell-evaled after delayed quoting.
- `config.status` replaces output files after generating temp output; failures in filesystem operations or read-only build trees surface late as `could not create` or write-failure errors.
- The dependency-file command creates dummy dependency include files based on generated Makefile syntax. If Automake output changes, the scan can miss files or create stale placeholders.

## Unresolved Cross-Chunk References

- The iconv probe logic begins before line 17143; this chunk only sees the final summary assignment.
- `$ac_header_list`, `$ac_func_list`, `$ac_subst_vars`, `$ac_config_headers`, `$ac_config_commands`, tool variables, option variables, and most Libtool variables are initialized earlier.
- The contents of `configure.tgt` are outside this chunk, so the actual target support matrix for `LIBGCOBOL_SUPPORTED` is not visible here.
- Earlier `strtof128` and `strfromf128` checks feed `have_iec_60559_libc_support`, but their probes are outside the requested range.
- `Makefile.in` and `libgcobol.spec.in` determine how `BUILD_LIBGCOBOL`, `LIBXML2_*`, `LIBQUAD*`, `USE_IEC_60559`, and `SPEC_LIBGCOBOL_DEPS` are consumed.
- The generated `config.h.in` controls which `confdefs.h` macros are materialized into the final header.
- `ltmain.sh` supplies most libtool runtime behavior; this chunk only embeds configuration values and helper functions around it.
- The runtime source files that use `HAVE_FLOAT128`, `USE_QUADMATH`, `USE_IEC_60559`, `HAVE_CLOCK_GETTIME`, and `HAVE_STRUCT_TM_TM_ZONE` are outside this configure-script chunk.

