# Research: sources/gcc/libquadmath/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_599bb9741904_0001: lines 1-9001
- chunk_f8b1b839de92_0002: lines 9002-16210

## Synthesized Findings

### chunk_599bb9741904_0001 lines 1-9001

# Chunk Research: chunk_599bb9741904_0001

Source path: `sources/gcc/libquadmath/configure`
Line range: 1-9001

## Scope

This chunk is the opening 9,001 lines of the generated GNU Autoconf script for the GCC Quad-precision Math Library, package `libquadmath` version `0.1`. The source file has 16,210 total lines, so this range covers the script prologue, option parsing, generic Autoconf helper functions, most early Automake checks, C compiler discovery, basic C/preprocessor/header probes, and the first large libtool setup block. The chunk ends inside libtool's host-specific shared-library support case, at the Interix branch comments, so the shared-library command matrix is incomplete in this chunk.

The file is generated shell, not hand-written application logic. Its operational contract is to probe the build/host/target environment, populate shell variables and `confdefs.h`, and later emit `config.status`, `config.h`, `Makefile`, dependency files, and `libtool`. This chunk reaches the point where libtool has selected compiler PIC/static flags and has started selecting shared-library link commands, but final libquadmath-specific feature tests such as `__float128`, math functions, symbol versioning, printf hooks, locale support, CET, and output generation occur after this line range.

## APIs And Interfaces

The user-facing interface in this chunk is the `configure` command-line and environment-variable surface. The option parser recognizes standard Autoconf installation and control flags, including `--prefix`, `--exec-prefix`, directory options, `--build`, `--host`, `--target`, `--srcdir`, `--cache-file`, `--help`, `--version`, `--quiet`, `--no-create`, and `--no-recursion`. It also validates package-specific options listed in `ac_user_opts`, including `--enable-multilib`, `--enable-silent-rules`, `--enable-version-specific-runtime-libs`, `--enable-dependency-tracking`, `--with-bugurl`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--enable-libtool-lock`, `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-symvers`, `--enable-cet`, `--enable-generated-files-in-srcdir`, and `--with-gcc-major-version-only`. Only some of these are consumed in this chunk; several are advertised or recorded for later sections.

The influential environment variables visible here are `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, and `CPP`, plus many tool overrides such as `INSTALL`, `STRIP`, `MKDIR_P`, `AWK`, `MAKEINFO`, `GREP`, `EGREP`, `FGREP`, `SED`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`, `AR`, `RANLIB`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `MAGIC_CMD`, `LTCC`, and `LTCFLAGS`. The script treats `build_alias`, `host_alias`, `target_alias`, `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, and `CPP` as precious cache variables and rejects cache reuse if they change across configure runs.

The internal shell helper API includes:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` from the M4sh layer.
- `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, and `ac_fn_c_check_func` from the Autoconf C-test layer.
- libtool helper state and generated fragments such as `func_fallback_echo`, `func_echo_all`, `lt_cv_*` cache variables, `global_symbol_pipe`, archive command templates, and tool command substitutions.

The generated output interface is represented by `ac_subst_vars`, which already lists many later substitutions: `PACKAGE`, `VERSION`, triplet variables, Automake variables, compiler and dependency variables, libtool variables, `toolexecdir`, `toolexeclibdir`, `LIBM`, `LIBQUAD_USE_SYMVER_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, and others. In this chunk, the script also starts `ac_config_headers` with `config.h` and schedules config commands such as `default-1` and `depfiles`.

## Control Flow

The first phase is defensive shell bootstrapping. The script normalizes shell behavior for zsh/POSIX shells, chooses portable `echo` behavior, detects `PATH_SEPARATOR`, resets locale variables, unsets environment variables known to perturb shells, may re-execute itself under `CONFIG_SHELL`, and defines M4sh primitives. It also probes `ln -s`, `mkdir -p`, `basename`, `dirname`, `expr`, and line-number support.

The second phase parses and validates command-line options. It maps `--enable-*` and `--with-*` names to shell variables, rejects invalid names, records unrecognized options for warning or fatal handling depending on `--enable-option-checking`, validates directory arguments as absolute where required, preserves old Autoconf `build`, `host`, and `target` aliases, and discovers `srcdir` by looking near the script for the unique file `Makefile.in`.

The third phase initializes diagnostic and cache state. It writes `config.log`, logs platform data and `PATH`, records a cleaned configure command line, installs cleanup traps, creates `confdefs.h`, loads `CONFIG_SITE` or prefix-based site scripts, loads or creates `config.cache`, and checks that precious variables have not changed since the cached run. This is the basis for all later probes.

The fourth phase begins the main body. It sets C compile/link command templates, requests `config.h`, locates `install-sh`/`install.sh`/`shtool`, verifies `config.sub`, canonicalizes build/host/target using `config.guess` and `config.sub`, and decomposes each triplet into CPU/vendor/OS fields. A libquadmath-specific comment explains the GCC convention that the top-level target becomes this target library's host. It then configures multilib defaults, `multi_basedir`, possible cross-compiling status for multilib subdirectories, and the noncanonical triplet variables used in generated files.

The fifth phase is Automake setup. It finds a BSD-compatible install program, checks that the build environment is sane, computes `program_transform_name`, finds or configures `missing`, `install_sh`, `STRIP`, `MKDIR_P`, `AWK`, and `MAKE`, chooses silent-rule defaults, checks nested make-variable support, detects out-of-source build conflicts, defines `PACKAGE=libquadmath` and `VERSION=0.1`, initializes `ACLOCAL`, `AUTOCONF`, `AUTOMAKE`, `AUTOHEADER`, and `MAKEINFO`, checks `rm -f` behavior, handles `--enable-version-specific-runtime-libs`, sets dependency-tracking conditionals, and schedules dependency-file generation.

The sixth phase discovers and validates the C toolchain. It searches for host-prefixed `gcc`, fallback `gcc`, host-prefixed `cc`, `cc`, and `cl.exe`; errors if no acceptable compiler is found; logs compiler version flags; performs an early link test to set `gcc_no_link`; detects executable and object suffixes; determines whether compiled programs can run or whether this is cross compilation; checks whether the compiler is GCC; selects default `CFLAGS`; probes ISO C89 support; verifies `-c -o`; and runs Automake dependency-mode detection through `depcomp`.

The seventh phase configures preprocessing and baseline C headers. It determines `CPP`, rejects broken preprocessors, finds long-line-safe `grep`, `egrep`, and `fgrep`, checks ANSI C headers, probes common headers (`sys/types.h`, `sys/stat.h`, `stdlib.h`, `string.h`, `memory.h`, `strings.h`, `inttypes.h`, `stdint.h`, `unistd.h`), handles Minix feature macros, and defines common extension macros such as `__EXTENSIONS__`, `_ALL_SOURCE`, `_GNU_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, and `_TANDEM_SOURCE`.

The eighth phase starts libtool configuration. It warns about whitespace in `pwd`, records libtool macro version `2.2.7a`, locates `ltmain.sh`, chooses robust shell printing, finds non-truncating `sed`, handles `--with-gnu-ld`, discovers `LD`, decides whether it is GNU ld, discovers `NM` or `DUMPBIN`, validates the nm interface, uses the earlier symlink result as `LN_S`, computes maximum command-line length, checks shell XSI and `+=` support, chooses reload commands, discovers `OBJDUMP`, selects a dependent-library recognition method by `host_os`, detects clang and possible LTO plugins, discovers `AR`, `STRIP`, and `RANLIB`, applies `--plugin` when supported, builds static-archive command templates, configures global symbol extraction through `NM`, handles `--enable-libtool-lock`, adjusts linker flags for selected ABIs, discovers Darwin tools, checks `dlfcn.h`, processes `--enable-shared`, `--enable-static`, `--with-pic`, and `--enable-fast-install`, defines `LIBTOOL='$(SHELL) $(top_builddir)/libtool'`, selects `objdir`, and probes compiler flags for PIC, static linking, and `-c -o`.

The chunk ends after initializing shared-library support variables and starting the GNU-ld shared-library command matrix. It covers AIX, AmigaOS, BeOS, Cygwin/MinGW/PW32/CEGCC, Haiku, and the opening of Interix handling, but not the remainder of that case statement.

## State And Data

Important shell state initialized in this range includes:

- Package identity: `PACKAGE_NAME='GCC Quad-precision Math Library'`, `PACKAGE_TARNAME='libquadmath'`, `PACKAGE_VERSION='0.1'`, `PACKAGE='libquadmath'`, and `VERSION='0.1'`.
- Build topology: `build`, `host`, `target`, their CPU/vendor/OS components, `*_alias`, `*_noncanonical`, `ac_tool_prefix`, `cross_compiling`, `multilib`, and `multi_basedir`.
- Source/build paths: `srcdir`, `ac_aux_dir`, `am_aux_dir`, `ac_abs_confdir`, `ac_pwd`, and later `objdir`.
- Output state: `ac_config_headers`, `ac_config_commands`, `confdefs.h`, `config.log`, `ac_configure_args`, `ac_subst_vars`, and `ac_precious_vars`.
- Tool state: `CC`, `CFLAGS`, `CPP`, `GCC`, `EXEEXT`, `OBJEXT`, `CCDEPMODE`, `GREP`, `EGREP`, `FGREP`, `SED`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `AR`, `AR_FLAGS`, `RANLIB`, `STRIP`, `MAKEINFO`, `AWK`, `MKDIR_P`, `INSTALL*`, and Darwin-specific tools.
- Libtool state: `macro_version`, `macro_revision`, `ltmain`, `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `global_symbol_pipe`, `old_archive_cmds`, `old_postinstall_cmds`, `need_locks`, `lt_prog_compiler_*`, `archive_cmds`, `archive_expsym_cmds`, `hardcode_*`, `export_*`, and `ld_shlibs`.

`confdefs.h` is the primary accumulated C preprocessor state. By line 9001 it has package macros, `STDC_HEADERS` when detected, common `HAVE_*` header macros, Minix macros when needed, feature-test macros, `HAVE_DLFCN_H` when detected, and `LT_OBJDIR`.

The script creates and removes many temporary `conftest*` files and directories. It relies on traps to clean these on exit and logs failing test programs to file descriptor 5 (`config.log`) for diagnosis.

## Dependencies

The script depends on POSIX-ish shell behavior, or on being able to find and re-execute a better shell via `CONFIG_SHELL` or common shell paths. It explicitly protects against shell, echo, printf, sed, grep, awk, make, rm, install, and filesystem portability problems.

External helper files are required from the source tree or its parents: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh`. Later generated output depends on `Makefile.in` and `config.h.in`, though this chunk primarily verifies source discovery through `Makefile.in`.

Toolchain dependencies include a C compiler, linker, preprocessor, symbol lister, archiver, ranlib, strip, object dumper, and optionally clang/LLVM LTO plugin support. Cross builds prefer host-prefixed tools and warn when falling back to unprefixed tools.

Platform dependencies are encoded through `build_os`, `host_os`, `host_cpu`, and `host_vendor`. This chunk contains host-specific behavior for AIX, Darwin/Rhapsody, GNU/Hurd, BSDs, Cygwin, MinGW, BeOS, Haiku, HP-UX, Interix, IRIX, Linux, NetBSD, OpenBSD, QNX, OSF, Solaris, SCO/UnixWare, AmigaOS, VxWorks, and others.

The generated Automake/libtool substitutions in this chunk are consumed later by `config.status` and by generated `Makefile`/`libtool` output after line 9001.

## Risks

Because this is generated Autoconf/libtool shell, manual edits are fragile. Small changes to quoting, `eval`, sed expressions, trap bodies, or temporary-file cleanup can break old shells or unusual hosts. The correct maintenance path is normally to edit `configure.ac`, `.m4` inputs, or the relevant Automake/libtool inputs and regenerate `configure`.

Cache reuse is deliberately strict for precious variables. Reusing `config.cache` after changing `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, or triplet aliases can cause an immediate configure error; bypassing this would risk inconsistent build results.

The `gcc_no_link=yes` path turns link/run tests into hard errors through `GCC_NO_EXECUTABLES`-style guards. Later checks that require linking must respect this state, especially for target-library builds using an incomplete cross compiler.

Cross-compilation behavior is nuanced. The script may mark `cross_compiling=maybe` from `--host` or multilib subdirectories and later promote it to `yes` only if compiled executables cannot run. Misreporting `--host`, `--target`, or `with_multisubdir` can change which probes are allowed.

Libtool detection is highly platform-sensitive. In this chunk, `AR` and `RANLIB` may be rewritten to include LTO plugin options, `LD` may be amended with ABI emulation flags, and shared-library support may be disabled for specific OS/linker combinations. These variables feed command templates much later, so local-looking edits can affect installed library naming, symbol export, rpath handling, or static/shared build behavior.

The chunk boundary is inside a `case $host_os` branch for shared-library linking. Any analysis that treats line 9001 as a complete libtool decision will miss remaining host-specific branches and final normalization of shared-library support.

## Unresolved Cross-Chunk References

The rest of libtool's shared-library command matrix continues after line 9001. It should resolve the Interix branch, remaining GNU-ld host cases, native-linker cases, runtime-path rules, library naming variables, and final `libtool` command generation.

Libquadmath-specific probes are mostly outside this chunk. Later chunks must cover `--with-toolexeclibdir`, `LIBM`, math-function checks, `__float128` availability, `BUILD_LIBQUADMATH`, symbol versioning, printf hook support, locale/i18n support, CET handling, generated-files-in-srcdir behavior, GCC version path selection, and final `config.status` output.

Several options are declared or advertised here but not fully consumed before line 9001: `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-symvers`, `--enable-cet`, `--enable-generated-files-in-srcdir`, and `--with-gcc-major-version-only`.

`ac_subst_vars` lists many substitutions whose final values are assigned later. Consumers merging per-file research should avoid assuming the values of `LIBM`, `MAINT`, `toolexeclibdir`, `LIBQUAD_USE_SYMVER_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, or `get_gcc_base_ver` from this chunk alone.

Final output generation, cache writing, conditional validation, `config.status` script emission, `Makefile` instantiation, dependency-file creation, and the embedded generated `libtool` script occur after this range.


### chunk_f8b1b839de92_0002 lines 9002-16210

# Chunk Research: chunk_f8b1b839de92_0002

Source path: `sources/gcc/libquadmath/configure`  
Line range: 9002-16210

## Scope

This chunk is the second requested slice of the generated GNU Autoconf/libtool `configure` script for the GCC Quad-precision Math Library. It starts inside libtool's platform-specific shared-library linker setup, finishes dynamic linker and hardcode policy detection, configures libtool `dlopen` and stripping support, reports shared/static build decisions, then moves into libquadmath-specific compiler, install-directory, math, locale, symbol-versioning, `__float128`, printf-hook, i18n, and CET probes. The final third writes the cache, validates Automake conditionals, generates `config.status`, and embeds the generated `libtool` script creation logic.

Because this is generated shell, the visible "APIs" are mostly command-line options, cache variables, substitution variables, generated files, and configure-time shell functions rather than application-callable routines.

## APIs And Entry Points

- Script entry point remains the top-level `configure` shell script; this chunk is executed as part of the normal configure control flow begun before line 9002.
- Generated outputs affected in this range include `config.status`, `Makefile`, `config.h`, dependency stamp files, depfiles, and `libtool`.
- Libtool configuration variables finalized here include `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `enable_dlopen*`, `striplib`, `old_striplib`, `enable_shared`, and `enable_static`.
- User-facing options handled or finalized in this range include `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-symvers`, `--enable-cet`, `--enable-generated-files-in-srcdir`, and `--with-gcc-major-version-only`.
- Libquadmath feature macros written to `confdefs.h` include `HAVE_MATH_H_SIGNGAM`, `HAVE_SQRTL`, `HAVE_CBRTL`, `HAVE_FEHOLDEXCEPT`, `HAVE_FESETROUND`, `HAVE_FEUPDATEENV`, `HAVE_FESETENV`, `HAVE_FETESTEXCEPT`, `HAVE_STRTOULL`, `HAVE_HIDDEN_VISIBILITY`, `HAVE_PRINTF_HOOKS`, `USE_NL_LANGINFO`, `USE_NL_LANGINFO_WC`, `USE_LOCALECONV`, and `USE_I18N_NUMBER_H`.
- Automake conditional variables set here include `ENABLE_DARWIN_AT_RPATH_*`, `MAINTAINER_MODE_*`, `LIBQUAD_USE_SYMVER_*`, `LIBQUAD_USE_SYMVER_GNU_*`, `LIBQUAD_USE_SYMVER_SUN_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, `am__EXEEXT_*`, and `am__fastdepCC_*`.

## Control Flow

1. Lines 9002-10026 complete libtool shared-library linker selection. The code branches primarily on `with_gnu_ld`, `host_os`, `host_cpu`, `host_vendor`, compiler basename, and compiler/linker probes. It assigns shared-library creation commands for GNU/Linux, AIX, Darwin, HP-UX, IRIX, Solaris, SysV, Windows-like hosts, and other supported targets, or disables shared library support with `ld_shlibs=no`.
2. Lines 10027-10220 decide whether `-lc` must be explicitly added when building shared libraries. This test compiles a temporary object, invokes the selected `archive_cmds`, greps verbose output for ` -lc `, caches `lt_cv_archive_cmds_need_lc`, and updates `archive_cmds_need_lc`.
3. Lines 10319-11030 compute dynamic linker characteristics. For GCC builds, the script extracts the compiler library search path with `$CC -print-search-dirs`, normalizes multilib directories, deduplicates with `awk`, and then sets host-specific library naming, soname, shlib path, search path, runpath override, and dynamic linker metadata.
4. Lines 11075-11101 convert hardcode capabilities into `hardcode_action` (`relink`, `immediate`, or `unsupported`) and adjust `enable_fast_install` based on relinking, inherited rpath, shared-library path behavior, and whether shared libraries are enabled.
5. Lines 11109-11541 configure libtool `dlopen` support. If `enable_dlopen` is not yes, related support remains unknown; otherwise the script searches for platform APIs (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, `dld_link`) and may compile/run temporary programs to determine whether a program, and then a statically linked program, can `dlopen` itself.
6. Lines 11564-11685 configure library stripping commands and report whether libtool supports shared libraries, whether shared/static libraries will be built, and AIX-specific static/shared namespace behavior.
7. Lines 11687-12457 restore C compiler state, schedule `libtool` generation, set Windows DLL install flags, handle Darwin `@rpath` and maintainer mode conditionals, rediscover/validate `CC`, check GNU C, `-g`, C89 mode, `-c -o`, dependency style, require GCC for libquadmath, and validate the C preprocessor.
8. Lines 12459-12909 calculate `toolexecdir` and `toolexeclibdir`, choose `LIBM`, check public headers, probe `math.h` `signgam`, and, when link tests are permitted, check for math and floating-point environment functions in `-lm`.
9. Lines 12910-13561 finish feature detection for math functions, hidden visibility, GNU/Sun/no symbol versioning, `__float128`, glibc-style printf hook APIs, locale APIs, i18n output digit rewriting, CET flags, and a powerpc64le Linux long-double attribute workaround.
10. Lines 13564-14004 write the cache twice around late substitutions, set `multilib_arg`, handle generated files in source directories, determine GCC version path filtering, register `Makefile`, compute `LIBOBJS`/`LTLIBOBJS`, check generated-file timestamps, and validate all required Automake conditionals.
11. Lines 14005-16210 create `config.status`. The generated script includes M4sh initialization, option parsing, recheck support, config log reopening, init commands, substitution escaping, `CONFIG_FILES`/`CONFIG_HEADERS`/`CONFIG_COMMANDS` dispatch, Makefile/config.h instantiation machinery, depfile creation, multilib support inclusion, and generated `libtool` script emission from `ltmain.sh`.

## State And Data Flow

- `ld_shlibs` and `can_build_shared` are central state gates. If platform probes fail, shared-library construction is disabled and later `enable_shared` is forced to `no`.
- `archive_cmds`, `archive_expsym_cmds`, `whole_archive_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_libdir_flag_spec`, and related libtool variables are progressively overwritten by host-specific case arms. These values are later quoted into `config.status` and finally emitted into the generated `libtool` script.
- Dynamic linker metadata flows from the `host_os` case into `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `shlibpath_overrides_runpath`, `version_type`, `need_lib_prefix`, `need_version`, `hardcode_into_libs`, and system library search path variables.
- The `GCC` flag is first used by libtool, then reset around the libquadmath compiler rediscovery. After the second compiler probe, `GCC` must equal `yes`; otherwise configure hard-fails with `libquadmath must be built with GCC`.
- `confdefs.h` is the accumulating source of generated `config.h` definitions. This chunk appends feature macros based on compile/link probes and later converts `confdefs.h` into an embedded `defines.awk` script inside `config.status`.
- `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, and `LIBS` are repeatedly saved, mutated for probes, and restored. Important temporary mutations include `-Werror`, `-ldl`, `-ldld`, `-lsvld`, `-lm`, `-fPIC -shared -Wl,--version-script`, `-Wl,-M`, and `-fcf-protection`.
- `toolexecdir` and `toolexeclibdir` depend on `version_specific_libs`, `with_cross_host`, `target_alias`, `gcc_version`, `MULTISUBDIR`, `with_toolexeclibdir`, and `$CC -print-multi-os-directory`.
- `XCFLAGS` is extended with `CET_FLAGS` when CET is enabled, and may receive `-mno-gnu-attribute` for qualifying `powerpc64le*-linux*` targets.
- `config.status` receives a large escaped snapshot of configure state, including compiler tools, libtool commands, conditionals, directory variables, multilib arguments, and package metadata.

## Dependencies

- Shell tools used heavily in this range include `sed`, `awk`, `grep`, `egrep`, `sort`, `diff`, `expr`, `tr`, `mkdir`, `rm`, `mv`, `cp`, `chmod`, `hostname`/`uname`, `dump`, `strings`, `printf`, and `cat`.
- Toolchain dependencies include `$CC`, `$CPP`, `$LD`, `$NM`, `$AR`, `$STRIP`, `$RANLIB`, `$OBJDUMP`, and platform tools such as Darwin `dsymutil`/`nmedit`/`lipo`/`otool`, AIX `dump`, OS/2 `emxexp`/`emximp`, and Amiga `a2ixlibrary`.
- Generated or auxiliary files referenced include `confdefs.h`, `conftest.*`, `conftest.map`, `confcache`, `config.log`, `$cache_file`, `Makefile.in`, `config.h.in`, `depcomp`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- Header and library probes depend on platform C library headers/functions: `fenv.h`, `langinfo.h`, `locale.h`, `wchar.h`, `wctype.h`, `limits.h`, `ctype.h`, `printf.h`, `errno.h`, `math.h`, `sqrtl`, `cbrtl`, `fe*` functions, `strtoull`, `dlopen`/`dlsym`, and locale/i18n GNU extensions.
- Target behavior depends on previously computed variables from earlier chunks: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `build`, `cross_compiling`, `gcc_no_link`, `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `lt_prog_compiler_*`, `_lt_dar_*`, `supports_anon_versioning`, `ac_subst_vars`, and many `ac_cv_*`/`lt_cv_*` cache variables.

## Risks And Edge Cases

- The range starts in the middle of a `case` branch from the prior chunk, so the opening context for libtool PIC/linker setup is not visible here. Interpreting line 9002 as a standalone shell fragment would be invalid.
- This file is generated from Autoconf, Automake, and libtool inputs. Direct edits are brittle because regeneration can overwrite them and because many shell fragments are double-quoted for delayed evaluation in generated `libtool`.
- Many platform branches are old or specialized. Small quoting changes can break hosts whose linkers require exact flag ordering, such as AIX, HP-UX, Darwin, Solaris, Windows-like targets, and SysV variants.
- Link tests are guarded by `gcc_no_link`; attempting a link after `GCC_NO_EXECUTABLES` is treated as a configure error. Cross builds therefore depend heavily on cache values and compile-only fallbacks.
- `archive_cmds_need_lc` executes the computed `archive_cmds` as part of detection. If a platform-specific command has side effects or assumes directories/files not set up by the probe, the cached result can be misleading.
- Dynamic linker search path extraction parses compiler and `/etc/ld.so.conf` output with shell, sed, awk, and glob includes. Unusual path syntax or unreadable include targets can affect `sys_lib_*_path_spec`.
- The `dlopen_self` tests run generated executables when not cross-compiling. Sandboxed, hardened, or restricted environments may report false negatives even when the target runtime supports the feature.
- `__float128` detection deliberately rejects LoongArch and has PowerPC complex-mode differences. A positive result controls `BUILD_LIBQUADMATH`; incorrect cache values can build or skip the library incorrectly.
- Symbol versioning detection distinguishes GNU and Sun linker map-file syntax. The Sun fallback uses `target_os`, while much of surrounding libtool logic keys on `host_os`; mismatches matter for Canadian/cross configurations.
- CET `--enable-cet=yes` hard-fails if the assembler lacks `setssbsy`; `auto` silently disables CET if the compile probe fails. It only considers i386/x86_64 Linux host triples.
- `config.status` generation performs extensive quoting and delimiter selection. Values containing newlines are stripped from cache variables, but unusual shell metacharacters in paths, compiler commands, or substitution variables still remain high-risk.
- The chunk writes and executes files (`confcache`, `config.status`, generated `libtool`, depfiles, `config.h`, `Makefile`) as normal configure behavior. These are build artifacts, not source edits.

## Unresolved Cross-Chunk References

- The libtool compiler/PIC setup case begins before line 9002; variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_wl`, `supports_anon_versioning`, `_lt_dar_allow_undefined`, and `with_gnu_ld` are initialized earlier.
- The full option parser, package metadata setup, initial cache loading, `ac_subst_vars`, `ac_config_headers`, and many helper functions are defined before this chunk.
- `config.status` continues to depend on templates and command tags declared before this range, especially `config.h`, `default-1`, `depfiles`, `libtool`, and `Makefile`.
- The generated `libtool` script body is copied from `$ac_aux_dir/ltmain.sh`, which is outside this chunk and not embedded here except for insertion points.
- The Makefile and config header templates that consume `LIBQUAD_USE_SYMVER_*`, `BUILD_LIBQUADMATH_*`, `GENINSRC_*`, `toolexeclibdir`, `LIBM`, `XCFLAGS`, and the feature macros are outside this line range.
- Tests or runtime code that consume detected macros such as `HAVE_PRINTF_HOOKS`, `USE_NL_LANGINFO`, `HAVE_HIDDEN_VISIBILITY`, and `HAVE_*` math functions are not visible in this configure-script chunk.

