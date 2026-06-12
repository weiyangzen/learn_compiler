# Research: sources/gcc/libgomp/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_30d8db12d553_0001: lines 1-9137
- chunk_90125ba54512_0002: lines 9138-17387
- chunk_7e4d190e6f87_0003: lines 17388-20189

## Synthesized Findings

### chunk_30d8db12d553_0001 lines 1-9137

# Chunk Research: chunk_30d8db12d553_0001

Source path: `sources/gcc/libgomp/configure`  
Line range: 1-9137

## Scope and Purpose

This chunk is the opening portion of the generated GNU Autoconf 2.69 `configure` script for GCC's `libgomp` runtime package, identified here as `GNU Offloading and Multi Processing Runtime Library 1.0`. It initializes a portable shell runtime, parses user options, establishes package/build metadata, validates the source and build directories, selects build tools, starts compiler and libtool probing, and begins platform-specific C/PIC/shared-library capability detection.

The file is generated shell code rather than hand-authored library logic. The APIs exposed by this chunk are mainly configure-time command-line options, environment variables, generated shell helper functions, cache variables, and Makefile/config substitution variables used by later `config.status`, Makefile generation, and libtool generation logic.

## Configure-Time Interface

User-facing options registered or handled in this chunk include standard Autoconf installation and system options plus libgomp/GCC/libtool options:

- Standard options: `--help`, `--version`, `--quiet`, `--silent`, `--cache-file`, `--config-cache`, `--no-create`, `--no-recursion`, `--srcdir`, `--prefix`, `--exec-prefix`, installation directory options, `--build`, `--host`, and `--target`.
- Libgomp/GCC options: `--enable-version-specific-runtime-libs`, `--enable-generated-files-in-srcdir`, `--enable-multilib`, `--with-toolexeclibdir`, `--enable-werror`, `--with-gcc-major-version-only` is listed but not handled in this range.
- Automake options: `--enable-silent-rules`, `--enable-dependency-tracking`.
- Libtool options: `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--disable-libtool-lock`, and `--enable-darwin-at-rpath` is listed but not handled in this range.
- Libgomp feature options listed for later handling but not implemented in this chunk include `--enable-maintainer-mode`, `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, and `--enable-cet`.

Influential environment variables declared as precious in this range are `build_alias`, `host_alias`, `target_alias`, `CPP`, `CPPFLAGS`, `FC`, `FCFLAGS`, `LDFLAGS`, and `LIBS`. `CC` and `CFLAGS` are deliberately handled outside the normal precious-variable mechanism for multilib correctness.

## Shell Helper APIs

The chunk defines reusable M4sh/Autoconf helper functions:

- `as_fn_unset VAR`: portable unset.
- `as_fn_set_status STATUS`: sets `$?` via `return`.
- `as_fn_exit STATUS`: exits safely even under traps or `set -e`.
- `as_fn_mkdir_p`: creates `$as_dir`, falling back through `mkdir`, `dirname`, `expr`, and `sed`.
- `as_fn_executable_p FILE`: executable regular-file test.
- `as_fn_append VAR VALUE`: optimized append, using `+=` when supported.
- `as_fn_arith ARG...`: arithmetic with shell arithmetic or `expr`.
- `as_fn_error STATUS ERROR [LINENO LOG_FD]`: formatted fatal error with optional `config.log` line context.

Autoconf test helpers defined here include:

- `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, and `ac_fn_c_try_run`.
- `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_compute_int`, and `ac_fn_c_check_type`.
- `ac_fn_fc_try_compile` and `ac_fn_fc_try_link`, which are defined before Fortran handling appears later.

These helpers communicate mostly through global shell state: `ac_ext`, `ac_compile`, `ac_link`, `ac_cpp`, `ac_objext`, `ac_exeext`, `cross_compiling`, warning flags, `confdefs.h`, `conftest.*`, cache variables, and `config.log` file descriptor 5.

## Control Flow

The top-level control flow in this chunk is:

1. Normalize shell behavior for Bourne compatibility, zsh quirks, locale, `IFS`, `PATH_SEPARATOR`, `CDPATH`, and noisy environment variables.
2. Locate the running script and, if needed, re-execute under a better `CONFIG_SHELL`.
3. Define portable shell helpers and discover primitive utilities such as `expr`, `basename`, `dirname`, `ln -s`, `mkdir -p`, and echo behavior.
4. Initialize package identity, default directories, substitution lists, accepted user options, and precious variables.
5. Parse command-line options manually, validate unrecognized options, validate absolute directory arguments, and initialize `build`, `host`, `target`, and early `cross_compiling` state.
6. Discover `srcdir`, validate the unique source file via `ac_unique_file`, save precious environment variables into cache-tracking state, and emit help/version output when requested.
7. Define Autoconf compile/link/preprocess/run helpers, open `config.log`, install cleanup traps, initialize `confdefs.h`, load `config.site`, and load or create the cache file.
8. Enter the main script body, request `config.h`, process early libgomp options, find the auxiliary directory, and canonicalize build/host/target via `config.guess` and `config.sub`.
9. Initialize Automake support: install tools, sanity checks, `missing`, `install-sh`, `strip`, `mkdir`, `awk`, `make`, silent rules, package identity, tar helpers, and `rm -f` behavior.
10. Configure multilib and target library install directories, including `toolexecdir`, `toolexeclibdir`, and `multi_basedir`.
11. Select and validate the C compiler, compiler flags, executable/object suffixes, GNU C status, ISO C89 mode, `-c -o` support, dependency tracking mode, and warning policy.
12. Find `ar`, `ranlib`, `makeinfo`, libtool support tools, `sed`, `grep`, `egrep`, `fgrep`, `ld`, `nm`/`dumpbin`, `objdump`, and optional LTO/LLVM plugin support.
13. Start libtool configuration: maximum command length, shell feature checks, reload commands, dependency-library recognition, C preprocessor sanity, static archive commands, symbol extraction, Darwin helper tools/flags, ANSI/header checks, shared/static/PIC/fast-install options, libtool output path, object directory, file magic, compiler boilerplate, and C compiler PIC flag selection.
14. The chunk ends in the middle of the libtool check for whether the chosen PIC flag actually works.

## State and Substitutions

Major output substitution variables initialized or populated in this chunk include:

- Package and install state: `PACKAGE`, `VERSION`, `PACKAGE_*`, `prefix`, `exec_prefix`, `bindir`, `libdir`, `includedir`, `toolexecdir`, `toolexeclibdir`, `multi_basedir`.
- Canonical system state: `build`, `build_cpu`, `build_vendor`, `build_os`, `host`, `host_cpu`, `host_vendor`, `host_os`, `target`, `target_cpu`, `target_vendor`, `target_os`, `target_alias`, `host_alias`, `build_alias`.
- Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `mkdir_p`, `AWK`, `SET_MAKE`, `AM_*`, `DEPDIR`, `CCDEPMODE`, `am__fastdepCC_*`, `BUILD_INFO_*`, `GENINSRC_*`.
- Compiler/tool state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `AR`, `AR_FLAGS`, `RANLIB`, `STRIP`, `MAKEINFO`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `lt_cv_*` cache variables, `with_gnu_ld`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, `LT_OBJDIR`, `MAGIC_CMD`, `deplibs_check_method`, `reload_cmds`, `old_archive_cmds`, `old_postinstall_cmds`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`.

`confdefs.h` is progressively appended with `PACKAGE_*`, `PACKAGE`, `VERSION`, `STDC_HEADERS`, standard `HAVE_*` header macros, `HAVE_DLFCN_H`, and `LT_OBJDIR`.

The trap installed around line 2450 is important global state: on exit or signal it writes cache variables, output variables, file substitutions, `confdefs.h`, signal state, and exit status to `config.log`, then removes `conftest*`, `confdefs*`, `conf$$*`, and `$ac_clean_files`.

## Dependencies

External commands and files used by this chunk include:

- POSIX shell commands and utilities: `sh`, `printf`, `print`, `echo`, `expr`, `sed`, `tr`, `hostname`, `uname`, `basename`, `dirname`, `rm`, `mkdir`, `rmdir`, `ln`, `cp`, `chmod`, `ls`, `sleep`, `sort`, `uniq`, `diff`, and `grep` variants.
- GCC source-tree auxiliary scripts: `install-sh`, `install.sh`, or `shtool`; `config.guess`; `config.sub`; `missing`; `depcomp`; `ltmain.sh`.
- Build tools: `make`, `awk`, `strip`, `gcc`/`cc`/`cl.exe`, `ar`, `ranlib`, `makeinfo`, `ld`, `nm`, `dumpbin`, `objdump`, `file`, optional `llvm-config`, and Darwin tools `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`.
- Compiler-generated temporary files: `conftest.*`, `confdefs.h`, `config.log`, `conftest.dir`, `.libs`, and temporary archive/shared-library probes.
- Optional site/cache inputs: `$CONFIG_SITE`, `$prefix/share/config.site`, `$prefix/etc/config.site`, `$cache_file`.

Several variables referenced in this range are supplied by top-level GCC configure machinery or later generated code, including `with_cross_host`, `with_target_subdir`, `with_multisrctop`, `with_multisubdir`, `ac_unique_file`, `ac_subdirs_all`, `ac_executable_extensions`, and many `lt_*` variables later expanded into the generated libtool script.

## Libgomp-Specific Behavior Visible Here

The chunk establishes libgomp package identity and several install/build policy decisions:

- `PACKAGE='libgomp'` and `VERSION='1.0'` are set for Automake and config headers.
- `--enable-version-specific-runtime-libs` selects a GCC-versioned install path under `$(libdir)/gcc/$(target_alias)/$(gcc_version)$(MULTISUBDIR)`.
- Without version-specific runtime libraries, cross-host builds install under `$(exec_prefix)/$(target_alias)/lib` or a user-provided `--with-toolexeclibdir`, while native/default builds use `$(libdir)` plus the compiler-reported multi-os directory.
- `--enable-generated-files-in-srcdir` controls `GENINSRC_TRUE/FALSE`, intended for release/pre-release generation of generated source/manual files.
- `--enable-werror` defaults to enabling `-Werror` under GCC unless explicitly disabled; `XCFLAGS` also receives `-Wall` under GCC.
- `--enable-multilib` defaults to `yes`; multilib subdirectories can force `cross_compiling=maybe` even when the default configuration is native.

Most OpenMP/runtime feature detection is not yet reached in this chunk, although output variables such as lock sizes, Fortran kind values, futex/TLS/symbol-versioning conditionals, plugin flags, and offload variables are predeclared in `ac_subst_vars`.

## Risks and Edge Cases

- This generated script is highly order-dependent. The libtool section explicitly warns that its macros lack encapsulation and should not be reordered.
- Cache consistency is strict for precious variables. If cached `CPP`, `CPPFLAGS`, `FC`, `FCFLAGS`, `LDFLAGS`, or `LIBS` differ from current values beyond whitespace, configure aborts and asks for `make distclean` or cache removal.
- Paths with unsafe shell characters in the build directory or `srcdir` abort configuration; whitespace in `pwd` only warns for libtool but may still cause fragile behavior.
- Several probes execute generated binaries when not cross-compiling; if cross-compiling is not declared with `--host`, configure aborts when it cannot run a test executable.
- Tool fallback can silently pick unprefixed tools in cross builds, only warning once. That can produce wrong archives or symbol tables if host-prefixed tools are absent.
- LTO plugin handling mutates `AR` and `RANLIB` by appending `--plugin` when supported. Misdetected plugins can affect archive creation beyond this chunk.
- `enable_werror` can make warning-producing compiler probes fail, although Autoconf/libtool attempts to compare against known boilerplate in some tests.
- The cleanup trap removes broad temporary patterns in the build directory. Generated code assumes these names are reserved for configure.
- `--with-toolexeclibdir` trailing slash normalization is simple `sed` string handling; unusual but valid path syntax may not round-trip exactly.
- The chunk ends while checking whether `lt_prog_compiler_pic` works. State such as `lt_cv_prog_compiler_pic_works`, `lt_prog_compiler_pic`, and later `enable_shared` decisions are incomplete at this boundary.

## Unresolved Cross-Chunk References

- `ac_unique_file` is required for source-directory validation but is assigned outside the visible range.
- `ac_subdirs_all` is used for recursive help but no subdirectory list is populated in this chunk.
- `with_cross_host`, `with_target_subdir`, `with_multisrctop`, and `with_multisubdir` come from GCC top-level/multilib configuration and are consumed further after this chunk.
- `gcc_version`, `MULTISUBDIR`, and `get_gcc_base_ver` are referenced or predeclared for install-path substitution but are resolved later.
- Predeclared libgomp outputs for Fortran support, OpenMP lock sizes/kinds, offload plugins, futex/TLS/CET/symbol-versioning, `CPU_COUNT`, `FLOCK`, `SYSROOT_CFLAGS_FOR_TARGET`, and versioned shared libraries are not computed in this chunk.
- The libtool C tag setup continues past line 9137, including the result of the PIC flag test, shared-library link commands, final `enable_shared`/`enable_static` reconciliation, generated `libtool` content, and `config.status` emission.
- Fortran compiler probing starts later despite Fortran helper functions being defined here.


### chunk_90125ba54512_0002 lines 9138-17387

# Chunk Research: chunk_90125ba54512_0002

Source: `sources/gcc/libgomp/configure`
Line range: 9138-17387

## Scope and Role

This chunk covers the middle-to-late body of the generated `libgomp` `configure` shell script. It starts inside libtool C compiler probing, performs most of the C and Fortran libtool tag configuration, then switches into libgomp-specific feature detection for headers, pthreads, offload plugins, allocation and timing APIs, futex/TLS support, visibility/export attributes, linker and symbol versioning features, testsuite helpers, target config inclusion, CET flags, cache writing, and the first OpenMP type-size computations.

The visible APIs are primarily Autoconf/libtool shell contracts: cached `*_cv_*` variables, generated `confdefs.h` preprocessor defines, Automake conditional variables ending in `_TRUE`/`_FALSE`, compiler/linker flag substitutions, and config-time fatal diagnostics through `as_fn_error`.

## APIs and Generated Outputs

- Libtool C compiler/linker state:
  - Tests `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_static_works`, and `lt_cv_prog_compiler_c_o`.
  - Mutates `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_can_build_shared`, and `need_locks`.
  - Populates linker command templates such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `old_archive_from_new_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`, and hardcoding-related variables.
  - Computes dynamic-linker metadata: `dynamic_linker`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `hardcode_action`, `variables_saved_for_relink`, and `enable_fast_install`.

- Libtool dynamic loading outputs:
  - Probes `dlopen`, `shl_load`, `dld_link`, and library variants `-ldl`, `-ldld`, `-lsvld`.
  - Sets `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `lt_cv_dlopen`, and `lt_cv_dlopen_libs`.

- Library build-mode outputs:
  - Decides `can_build_shared`, `enable_shared`, `enable_static`, `striplib`, and `old_striplib`.
  - Adds `ac_config_commands="$ac_config_commands libtool"`.
  - Sets host DLL flags in `lt_host_flags` and Darwin conditional `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`.

- Maintainer and Fortran support:
  - Parses `--enable-maintainer-mode`, sets `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE/FALSE`, and `MAINT`.
  - Creates/touches `libgfortran.spec` and appends `-L.` to `FCFLAGS`.
  - Selects `FC` from `$GFORTRAN`, `${ac_tool_prefix}gfortran`, or `gfortran`; determines `ac_cv_fc_compiler_gnu`, `GFC`, and `ac_cv_prog_fc_g`.
  - Runs a full libtool Fortran tag setup when `FC` is usable, populating `_FC` variants of linker, PIC, archive, dependency, hardcode, and shared-library variables.
  - Appends `-Wall -L../libgfortran` and later CET flags to `FCFLAGS`.
  - Sets `USE_FORTRAN_TRUE/FALSE` from `ac_cv_fc_compiler_gnu`.

- Header and function defines:
  - Defines `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`.
  - Checks and may define `HAVE_PTHREAD_H`, `HAVE_UNISTD_H`, `HAVE_SEMAPHORE_H`, `HAVE_SYS_LOADAVG_H`, `HAVE_SYS_SYSCTL_H`, and `HAVE_SYS_TIME_H`.
  - Iterates externally prepared `$ac_header_list` and `$ac_func_list`, producing `HAVE_*` defines for each detected header/function.
  - Checks common libgomp functions and allocation APIs: `getloadavg`, `clock_gettime`, `strtoull`, `aligned_alloc`, `posix_memalign`, `memalign`, and `_aligned_malloc`.
  - May define `HAVE_CLOCK_GETTIME` after adding `-lrt`.
  - Compile-probes and may define `HAVE_UNAME`, `HAVE_GETHOSTNAME`, and `HAVE_GETPID`.

- Threading, runtime, and target-feature defines:
  - Determines pthread linkage using `-pthread` first, then `-lpthread`; sets `XPCFLAGS=" -Wc,-pthread"` for the libtool compile path when appropriate.
  - Defines `LIBGOMP_USE_PTHREADS` unless `libgomp_use_pthreads=no`; defines `LIBGOMP_OFFLOADED_ONLY` for accelerator-only targets; defines `OFFLOAD_DEFAULTED` when requested upstream.
  - Computes and defines `SIZEOF_VOID_P`.
  - Checks plugin support with `dlsym` in `-ldl`, sets `DL_LIBS`, and defines `PLUGIN_SUPPORT` or errors if offloading was requested without plugin support.
  - Parses `--enable-offload-targets`, determines `PLUGIN_NVPTX`, `PLUGIN_GCN`, `offload_plugins`, `offload_targets`, `offload_additional_options`, and `offload_additional_lib_paths`, and defines `OFFLOAD_PLUGINS`.
  - Sets Automake conditionals `PLUGIN_NVPTX_TRUE/FALSE` and `PLUGIN_GCN_TRUE/FALSE`.
  - Handles Darwin broken POSIX semaphores with `HAVE_BROKEN_POSIX_SEMAPHORES`.
  - Handles RTEMS `_Mutex_Control` detection with `HAVE_STRUCT__MUTEX_CONTROL`.
  - Parses `--enable-linux-futex`, validates Linux/uClinux `SYS_gettid` and `SYS_futex`, and warns when NPTL support is uncertain.
  - Checks pthread affinity APIs and may define `HAVE_PTHREAD_AFFINITY_NP`.
  - Parses `--enable-tls`, detects real `__thread` support, and may define `HAVE_TLS`; separately detects emutls codegen and may define `USE_EMUTLS`.
  - Checks and may define `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, `HAVE_ATTRIBUTE_ALIAS`, `HAVE_SYNC_BUILTINS`, `HAVE_AS_SYMVER_DIRECTIVE`, `HAVE_SYMVER_SYMBOL_RENAMING_RUNTIME_SUPPORT`, and `LIBGOMP_GNU_SYMBOL_VERSIONING`.

- Linker and symbol versioning outputs:
  - Resolves `LD` from `gcc -print-prog-name=ld`, `$PATH`, or user override.
  - Sets `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `libgomp_ld_is_gold`, `libgomp_ld_is_mold`, `libgomp_ld_is_wild`, `libgomp_gnu_ld_version`, `OPT_LDFLAGS`, and sometimes `SECTION_LDFLAGS`.
  - Parses `--enable-symvers` and normalizes it to `no`, `gnu`, or `sun`.
  - Checks shared `libgcc_s` availability, including suffix discovery through a `-shared -shared-libgcc` verbose compile.
  - Sets conditionals `LIBGOMP_BUILD_VERSIONED_SHLIB_TRUE/FALSE`, `LIBGOMP_BUILD_VERSIONED_SHLIB_GNU_TRUE/FALSE`, and `LIBGOMP_BUILD_VERSIONED_SHLIB_SUN_TRUE/FALSE`.

- Testsuite/build helper outputs:
  - Determines `CPU_COUNT` through `getconf`, `nproc`, OS-specific tools, and fallback sources.
  - Finds `FLOCK` from `flock` or, if `perl` is available, falls back to `${srcdir}/testsuite/flock`.
  - Sources `${srcdir}/configure.tgt`, then applies target-provided `XCFLAGS`, `config_path`, and `tmake_file`.
  - Builds `tmake_file` as Makefile-ready `$(srcdir)/config/...` entries for existing config fragments.
  - Writes/updates `confcache`.
  - Sets `multilib_arg` and `link_gomp`.
  - Begins OpenMP ABI integer computations: `INTPTR_T_KIND`, `OMP_INT128_SIZE`, `OMP_DEPEND_KIND`, `OMP_LOCK_SIZE`, `OMP_LOCK_ALIGN`, and starts `OMP_NEST_LOCK_SIZE`.

## Control Flow

The chunk is linear shell generated from Autoconf macros, but it contains several large decision trees.

1. C libtool compiler validation continues from a previous chunk. The script compiles or links `conftest` programs to validate PIC, static, and `-c -o` support. Failed PIC disables shared builds; failed static support clears `lt_prog_compiler_static`; failed `-c -o` may force hard-link locking or warn that parallel make is unsafe.

2. Libtool linker support branches first on whether GNU ld interface should be used. Large `case $host_os` blocks then assign per-platform shared-library command templates, symbol export mechanisms, runtime path behavior, and dynamic linker metadata. The branch covers Windows-like, Darwin, AIX, Linux/GNU/uClinux, Solaris, BSDs, HP-UX, IRIX, QNX, OS/2, VxWorks, and other hosts.

3. Dynamic loading support is detected only if `enable_dlopen=yes`. The script picks native loader APIs by OS, probes fallback libraries, then for `dlopen` tries runtime self-dlopen tests unless cross-compiling. Results are collapsed into user-facing `enable_dlopen_self` and `enable_dlopen_self_static`.

4. C libtool setup closes by reporting shared/static library choices and restoring C compilation variables.

5. Maintainer mode and host DLL install flags are set, then Fortran discovery begins. If `FC` is unavailable or `no`, the Fortran libtool tag is skipped. Otherwise, the chunk repeats much of the libtool setup for the Fortran tag using `_FC` variables, including compiler dependency parsing, PIC/static flag detection, shared-linker command generation, dynamic linker properties, libc-link decision, and hardcode action.

6. After restoring C mode, libgomp-specific checks run. Header tests precede pthread linkage tests. Accelerator-only targets skip pthread requirements, while most hosts must link a pthread test or configure aborts.

7. Offload plugin parsing is driven by `enable_offload_targets`. Each comma-separated target may include an install directory after `=`, maps currently to `nvptx` or `gcn`, and is accepted only for supported host/target pointer-size combinations.

8. Linux futex detection is gated by target OS and `--enable-linux-futex`. Default mode first verifies syscall compile/link availability, then probes NPTL-related pthread symbols or warns if runtime pthread support is uncertain. Explicit `yes` turns missing syscall definitions into a fatal error.

9. TLS detection has different paths for cross and native builds. Cross builds use compile/link tests. Native builds run test programs, including a pthread test that verifies `__thread` storage differs by thread. If native static-link testing unexpectedly reaches a cross-running branch, it errors through Autoconf's standard cross-compile diagnostic.

10. Linker feature detection resolves `LD`, classifies GNU/non-GNU and gold/mold/wild variants, derives a numeric version, chooses optimization flags, normalizes symbol versioning mode, and verifies `.symver` assembler support.

11. The chunk ends after target-specific setup and cache writing. It starts the OpenMP lock ABI size computation by temporarily adding the discovered `omp-lock.h` include path to `CFLAGS`; the final `OMP_NEST_LOCK_SIZE` result and subsequent config substitutions are outside this chunk.

## State and Side Effects

- Mutates process-wide shell variables heavily: `CFLAGS`, `FCFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CC`, `FC`, `GCC`, `LD`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_symvers`, `enable_tls`, `enable_cet`, `XCFLAGS`, and many libtool variables. Most temporary compiler/linker flag changes are saved and restored locally, but some changes are intentionally retained, including `LIBS="-lpthread $LIBS"` when `-lpthread` is required, `LIBS="-lrt $LIBS"` when `clock_gettime` needs librt, `DL_LIBS=-ldl`, and appended `FCFLAGS`.
- Writes numerous temporary files and directories: `conftest.*`, `conftest` directories, `out/`, `conftest.err`, `conftest.er2`, `conftest.exp`, `conftest.s`, `conftest.so`, and `libgfortran.spec`.
- Appends preprocessor definitions to `confdefs.h`.
- Writes `confcache`, compares it with `$cache_file`, and updates `$cache_file` atomically for path-like cache names when writable.
- Sources `. ${srcdir}/configure.tgt`, importing target-specific shell state such as `XCFLAGS`, `config_path`, `tmake_file`, and possibly `libgomp_use_pthreads` or other target switches.
- Reads host system files and commands for detection: `/etc/ld.so.conf`, `/proc/cpuinfo`, Windows registry paths under `/proc/registry`, `dmesg`, `system_profiler`, `sysctl`, `psrinfo`, `kstat`, `lscpu`, `getconf`, `nproc`, `getconf GNU_LIBPTHREAD_VERSION`, compiler output, linker `--version`, `objdump`, and `dump` on AIX.

## Dependencies

- Autoconf helper functions defined earlier in the file: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_compute_int`, `ac_fn_fc_try_compile`, `ac_fn_fc_try_link`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_type`, and `as_fn_error`.
- Tool variables and commands established earlier: `$CC`, `$GFORTRAN`, `$FC`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `$AWK`, `$ECHO`, `$RM`, `$SHELL`, `$CPP`, `$CPPFLAGS`, `$CFLAGS`, `$FCFLAGS`, `$LDFLAGS`, `$LIBS`, `$host`, `$host_os`, `$host_cpu`, `$host_vendor`, `$target`, `$target_os`, `$srcdir`, `$toolexeclibdir`, `$bindir`, `$libexecdir`, `$target_alias`, `$gcc_version`, `$cache_file`, `$ac_objext`, `$ac_exeext`, and many libtool values seeded before line 9138.
- Runtime/system dependencies for feature tests include pthread headers/libraries, dynamic loader libraries, librt, GNU or native ld, assembler support for `.symver` and CET instructions, and platform-specific CPU-count commands.
- Target configuration depends on `${srcdir}/configure.tgt` and files under `${srcdir}/config/`, including `omp-lock.h` and target makefile fragments.

## Risks and Edge Cases

- Generated libtool platform tables are brittle by design. A small edit in one host branch can break shared library naming, rpath behavior, import library generation, or relinking only on that OS.
- Many tests execute compiler/linker commands via `eval` and interpolate previously computed command templates. Quoting changes can alter behavior for compiler paths or flags containing spaces.
- Feature detection uses cache variables aggressively. Stale `config.cache` values can bypass tests and produce inconsistent `confdefs.h`, libtool settings, or ABI constants.
- Several probes run test executables. Cross-compilation paths often degrade to compile/link-only results, but some native-only branches call `as_fn_error` if they unexpectedly need to run while cross-compiling.
- The pthread detection permanently prepends `-lpthread` to `LIBS` if `-pthread` is insufficient. Later `link_gomp` includes `$LIBS`, so an early detection result affects installed specs and final linkage.
- Plugin support is fatal when offload targets are requested but `dlsym` in `-ldl` is unavailable. This couples offload configuration to host dynamic-loading support.
- Offload target parsing silently skips unsupported plugin/host pointer-size combinations after setting plugin flags to `0`; users may request a target that does not result in a configured plugin unless other diagnostics exist outside this chunk.
- TLS native detection depends on running a pthreaded executable and assumes the address of a `__thread` variable differs across threads. Broken runtime TLS may be caught, but cross builds cannot run the equivalent test.
- CET auto-detection is limited to Linux x86/x86_64 hosts and requires both target multi-byte NOP support and assembler support for `setssbsy`. Explicit `--enable-cet=yes` makes missing assembler support fatal.
- The `with_gnu_ld = "notbroken"` branch for `--gc-sections` appears intentionally disabled or unreachable in normal `yes/no` flows; `OPT_LDFLAGS=-Wl,-O1` is the active GNU ld optimization path.
- CPU-count detection executes many host commands and parses localized or platform-specific output. It falls back to `1`, which is safe but may underutilize testsuite parallelism.
- The chunk starts an ABI-sensitive OpenMP lock-size computation at the very end. Failure to find or include the right `omp-lock.h` can make `OMP_LOCK_SIZE` fatal or produce incorrect ABI constants.

## Unresolved Cross-Chunk References

- The chunk begins mid-libtool setup. Initial definitions for C libtool variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `compiler`, `lt_simple_compile_test_code`, `lt_simple_link_test_code`, `ac_compile`, `ac_link`, `need_locks`, `can_build_shared`, `enable_shared`, `enable_static`, and `save_CFLAGS` are from earlier lines.
- The large C libtool branch depends on prior linker discovery and platform variables. Earlier chunks likely set `with_gnu_ld`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `host_alias`, `cc_basename`, and common libtool support functions.
- `$ac_header_list`, `$ac_func_list`, `enable_offload_targets`, `enable_offload_defaulted`, `libgomp_use_pthreads`, `libgomp_offloaded_only`, `multilib`, and `config_path` are referenced but not fully initialized in this chunk.
- The sourced `${srcdir}/configure.tgt` is not visible here. It can alter `XCFLAGS`, `tmake_file`, `config_path`, target pthread behavior, and other target-specific state that subsequent checks consume.
- The line range stops immediately after beginning the `OMP_NEST_LOCK_SIZE` computation. Its result handling, additional OpenMP ABI constants, generated substitution validation, `config.status` creation, and Makefile/libtool output emission are in later chunks.
- The final meaning of many Automake conditionals and substitutions is outside this chunk; this chunk only sets shell variables that later `config.status` or generated Makefile fragments consume.


### chunk_7e4d190e6f87_0003 lines 17388-20189

# Chunk Research: chunk_7e4d190e6f87_0003

Source path: `sources/gcc/libgomp/configure`  
Line range: 17388-20189

## Scope

This chunk covers the end of libgomp's generated Autoconf `configure` script. It starts in the final OpenMP/Fortran ABI sizing checks, then performs configure finalization, writes `config.status`, and optionally executes that generated script. The chunk is primarily generated Autoconf, Automake, and Libtool shell code rather than hand-written runtime logic.

## APIs and Generated Interfaces

- `ac_fn_c_compute_int "$LINENO" EXPR VAR ""` is used for compile-time integer probes of OpenMP lock ABI properties, including `__alignof (omp_nest_lock_t)`, `sizeof (omp_lock_25_t)`, `__alignof (omp_lock_25_t)`, `sizeof (omp_nest_lock_25_t)`, and `__alignof (omp_nest_lock_25_t)`.
- `as_fn_error STATUS MESSAGE LINENO LOG_FD` is the central fatal-error API for unsupported ABI cases and generated-script failures.
- `as_fn_append VAR VALUE`, `as_fn_arith`, `as_fn_mkdir_p`, `as_fn_executable_p`, and `as_fn_unset` are emitted into `config.status` as portable shell helper APIs.
- `config.status` is generated as the main external interface from this range. It supports `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, `--header=FILE[:TEMPLATE]`, `--quiet`, and explicit target tags.
- Generated `config.status` recognizes targets for `config.h`, `default-1`, `depfiles`, `libtool`, `omp.h`, `omp_lib.h`, `omp_lib.f90`, `libgomp_f.h`, `Makefile`, `testsuite/Makefile`, `libgomp.spec`, `testsuite/libgomp-test-support.pt.exp`, and `testsuite/libgomp-site-extra.exp`.
- The generated file-substitution path creates `subs.awk` from `ac_subst_vars` and applies sed plus awk substitution to `CONFIG_FILES`.
- The generated header-substitution path creates `defines.awk` from `confdefs.h` and applies it to `CONFIG_HEADERS`, including `config.h`.
- The `libtool` command writes a generated libtool script to `$ofile`, with the default C tag and an appended `FC` tag configuration.

## Control Flow

1. The chunk completes ABI probing for OpenMP lock types. `sizeof (omp_lock_25_t)` is mandatory and aborts on failure. The other visible alignment and nested-lock size probes do not have local `else` aborts in this chunk.
2. It computes Fortran kind values for OpenMP lock representations. Lock kinds default to their C struct sizes, but are forced to `8` when the lock is larger than 8 bytes or its alignment exceeds its size. This is explicitly a pointer-sized fallback for installed Fortran modules.
3. If the Fortran compiler is GNU, it validates `OMP_DEPEND_KIND`: kind 16 requires `OMP_INT128_SIZE == 16`; otherwise the kind must be 8. Failure aborts configure.
4. `CFLAGS` is restored from `save_CFLAGS`, then `get_gcc_base_ver` is selected as either `cat` or a sed command that strips a GCC version to its major number when `--with-gcc-major-version-only=yes`.
5. The script appends the final generated output files to `ac_config_files`.
6. It writes `confcache`, filters cache variables containing newlines, compares against `$cache_file`, and updates the cache atomically where possible.
7. Prefix defaults, `DEFS`, `LIBOBJS`, and `LTLIBOBJS` are finalized. Automake conditionals such as `GENINSRC`, `AMDEP`, plugin conditionals, versioned-shlib conditionals, and `USE_FORTRAN` are sanity-checked.
8. The configure script writes a new `$CONFIG_STATUS` shell script. This emitted script initializes portable shell behavior, parses `config.status` arguments, logs execution, installs captured configure state, prepares substitution scripts, processes requested files/headers/commands, and exits through `as_fn_exit`.
9. If `no_create != yes`, configure closes `config.log` fd 5 temporarily, invokes `$SHELL $CONFIG_STATUS` with `--quiet` when requested, reopens `config.log`, and exits nonzero if `config.status` failed.
10. At the end, unrecognized configure options produce a warning unless option checking is disabled.

## State and Data

- OpenMP ABI state: `OMP_LOCK_SIZE`, `OMP_LOCK_ALIGN`, `OMP_NEST_LOCK_SIZE`, `OMP_NEST_LOCK_ALIGN`, `OMP_LOCK_25_SIZE`, `OMP_LOCK_25_ALIGN`, `OMP_NEST_LOCK_25_SIZE`, `OMP_NEST_LOCK_25_ALIGN`, `OMP_LOCK_KIND`, `OMP_NEST_LOCK_KIND`, `OMP_LOCK_25_KIND`, `OMP_NEST_LOCK_25_KIND`, `OMP_DEPEND_KIND`, and `OMP_INT128_SIZE`.
- Build-option state: `with_gcc_major_version_only`, `get_gcc_base_ver`, `prefix`, `exec_prefix`, `DEFS`, `LIBOBJS`, `LTLIBOBJS`, `EXEEXT`, and Automake conditional variables.
- Generated-output state: `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `CONFIG_STATUS`, `ac_write_fail`, `as_write_fail`, and `ac_clean_files`.
- Cache state: `cache_file`, `confcache`, `ac_cv_*` variables, `ac_cv_env_*` variables, and shell variables filtered through `set`.
- `config.status` runtime state: `ac_need_defaults`, `ac_config_targets`, `ac_configure_extra_args`, `ac_cs_recheck`, `ac_cs_silent`, `debug`, `tmp`, `ac_tmp`, `ac_file`, `ac_mode`, `ac_tag`, `ac_file_inputs`, and computed source/build directory variables.
- Libtool state captured into generated script: `macro_version`, `macro_revision`, `enable_shared`, `enable_static`, `pic_mode`, `host`, `build`, tool variables such as `SED`, `GREP`, `LD`, `NM`, `AR`, and compiler/linker variables for both default C and `FC` tags.

## Dependencies

- Depends on earlier chunks for definitions and values of `ac_fn_c_compute_int`, `as_fn_error`, `as_echo`, `ac_subst_vars`, `confdefs.h`, `save_CFLAGS`, OpenMP lock type declarations, Fortran compiler detection, libtool probe variables, Automake conditional variables, and command-line option parsing.
- Uses POSIX shell utilities and portable fallbacks: `sed`, `awk`, `grep`, `expr`, `sort`, `diff`, `mv`, `rm`, `mkdir`, `mktemp`, `chmod`, `hostname`, `uname`, `tr`, `cat`, and shell builtins.
- Uses source/build templates and helper scripts: `*.in` templates for listed `CONFIG_FILES`, `config.h.in`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- Depends on Libtool substitution variables collected before this chunk, including default C compiler/linker settings and Fortran `FC` tag settings.
- The dependency-file command reads generated Makefiles and creates dummy dependency include files under each Makefile's `$(DEPDIR)`.

## Risks and Edge Cases

- Fortran OpenMP module ABI selection assumes 8-byte pointers even when the actual target pointer size differs, because installed Fortran modules are not multilibbed here. This can be risky for unusual targets.
- Several visible `ac_fn_c_compute_int` calls for alignments and nested-lock sizes do not abort locally on failure. Later use of unset or unexpected values would depend on earlier/default behavior outside this chunk.
- The cache writer intentionally drops variables containing newlines and warns for `_cv_` variables. This avoids malformed cache files but can hide complex cached values.
- Cache update is only atomic for some path shapes and writability cases. It avoids updating `/dev/null` and logs when the cache is unwritable.
- `config.status` creation relies heavily on here-documents, sed quoting, awk code generation, and delimiter collision avoidance. Incorrect values in substitution variables can still stress quoting paths.
- The substitution machinery has portability-specific branches for CR handling, broken `echo`, shell append support, `mkdir -p`, zsh, DJGPP, MSYS, AIX, HP-UX, UWIN, SunOS, and DOS config.log handling.
- `CONFIG_FILES` parsing may use `eval set x "$CONFIG_FILES"` when quoted targets are detected. This is generated Autoconf behavior but remains sensitive to quoting correctness.
- The dependency stub generator scans generated Makefiles with sed/grep and creates `# dummy` files. Unusual Automake formatting or paths with difficult characters could be missed.
- Libtool generation copies parts of `$ac_aux_dir/ltmain.sh`; if that file is missing or has unexpected markers, libtool creation fails.
- The final `config.status` execution is skipped when `no_create=yes`; in that mode this chunk creates `config.status` but not the configured output files.

## Unresolved Cross-Chunk References

- The definitions of OpenMP lock C types and the previous `sizeof (omp_lock_t)`, `sizeof (omp_nest_lock_t)`, `OMP_DEPEND_KIND`, and `OMP_INT128_SIZE` probes are outside this chunk.
- The full origin of `ac_subst_vars`, `confdefs.h`, and all substituted variables is outside this chunk.
- The complete set of `CONFIG_COMMANDS` is partially visible through target handling, but initial population of `config.h`, `default-1`, `depfiles`, and `libtool` commands occurs before this range.
- The values of Libtool variables used to emit default and `FC` tag configurations are established in earlier Libtool probe sections.
- The templates named in `ac_config_files` are not shown here, so the exact generated contents of `omp.h`, Fortran module headers, Makefiles, testsuite support files, and `libgomp.spec` require cross-chunk or cross-file review.
- Behavior after generated files exist, including actual compilation and installation semantics, is handled by generated Makefiles and libtool outside this source range.

