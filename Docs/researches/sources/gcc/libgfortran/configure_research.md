# Research: sources/gcc/libgfortran/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e75282e0124e_0001: lines 1-9092
- chunk_c88aec14b26b_0002: lines 9093-17459
- chunk_62ccfb827d0c_0003: lines 17460-29682
- chunk_043918ee57dc_0004: lines 29683-35759

## Synthesized Findings

### chunk_e75282e0124e_0001 lines 1-9092

# Chunk Research: chunk_e75282e0124e_0001

Source path: `sources/gcc/libgfortran/configure`
Line range: 1-9092

## Scope and Role

This chunk covers the beginning and early middle of the generated Autoconf script for GCC's `libgfortran` runtime. It starts with the portable shell bootstrap, option parsing, help/version output, reusable Autoconf probe functions, cache/config logging setup, and initial `confdefs.h` population. It then enters the main configure body, canonicalizes build/host/target triplets, sets up Automake and multilib state, discovers the C compiler and common build tools, seeds many libgfortran header/function probes for later checks, configures core libgfortran feature flags, and begins Libtool setup.

The chunk ends inside Darwin/Rhapsody Libtool tool discovery after a prefixed `dsymutil` probe. The remainder of the Libtool Darwin tool setup and later libgfortran runtime probes continue after line 9092.

## Visible APIs and Probe Functions

- M4sh helper functions defined here include `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- C probe helpers include `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, and `ac_fn_c_check_member`.
- Fortran probe helpers defined but not yet heavily used in this chunk include `ac_fn_fc_try_compile` and `ac_fn_fc_try_link`.
- User-facing configure options parsed or documented in this chunk include standard directory/program options plus `--enable-version-specific-runtime-libs`, `--enable-silent-rules`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-dependency-tracking`, `--enable-cet`, `--enable-symvers`, Libtool shared/static/PIC/fast-install/lock options, `--enable-darwin-at-rpath`, `--enable-largefile`, `--enable-libquadmath-support`, `--with-build-libsubdir`, `--with-toolexeclibdir`, `--with-gnu-ld`, and `--with-gcc-major-version-only`.
- Output variables advertised in `ac_subst_vars` cover compiler and tool selections (`CC`, `CPP`, `FC`, `LD`, `AS`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `LLVM_CONFIG`, `DSYMUTIL`, etc.), Automake conditionals, Libtool outputs, libgfortran feature flags, install paths, multilib paths, pthread and quadmath variables, and generated object lists.

## Control Flow

- Lines 1-570 perform shell portability setup: force POSIX-ish behavior where possible, locate the running script, unset hostile environment variables, optionally re-exec under `CONFIG_SHELL`, select portable `echo`/`printf`, detect `ln -s` and `mkdir -p`, and initialize package metadata.
- Lines 899-1377 parse command-line options and `VAR=VALUE` assignments. The parser validates feature/package/env names, records unrecognized options according to `--enable-option-checking`, canonicalizes directory arguments, sets preliminary `build`, `host`, `target`, and captures "precious" environment variables for cache consistency.
- Lines 1381-1595 implement `--help`, recursive help, and `--version`; if one of these modes is requested the script exits before doing build probes.
- Lines 1596-2327 define reusable Autoconf test functions. These functions write `conftest` programs, compile/preprocess/link/run them, preserve log line numbers, and return shell status without directly mutating higher-level feature variables except through caller-supplied cache variable names.
- Lines 2328-2745 create and configure `config.log`, install cleanup/signal traps, seed `confdefs.h`, source site scripts, load or create the cache file, append initial header/function probe lists, and reject cache reuse if precious variables changed incompatibly.
- Lines 2746-2969 start the main body, find auxiliary scripts (`install-sh`, `config.guess`, `config.sub`), canonicalize build/host/target, compute `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, and set target-prefixed program names when requested.
- Lines 2970-3592 initialize Automake: install program selection, build-environment sanity checks, missing/install helper paths, stripping, `mkdir -p`, `awk`, `make` behavior, silent rules, package identity, tar helpers, `rm -f` sanity, and maintainer mode.
- Lines 3593-3707 handle multilib and dependency-tracking setup. They compute `multi_basedir`, possibly turn `cross_compiling` to `maybe` for multilib subdirectories, set `LIBGFOR_IS_NATIVE`, create `default-1` and `depfiles` config commands, and discover make include syntax.
- Lines 3708-5234 discover and validate the C toolchain and preprocessor. The script searches prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, tests whether linking is possible (`gcc_no_link`), computes executable/object suffixes, decides whether compiled programs can run, checks GNU C, default `CFLAGS`, C89 mode, `-c -o`, dependency style, `CPP`, `GREP`, `EGREP`, ANSI headers, common system headers, Minix/extension macros, and installation directories for runtime libraries.
- Lines 5235-5966 repeat the C compiler discovery path for the libgfortran-specific multilib-adjusted compiler context and re-evaluate dependency style. This repetition is intentional: comments say `CC` is forced away from precious-variable semantics so multilib-adjusted values are used.
- Lines 5975-6280 set GCC-dependent libgfortran flags and feature conditionals. With GCC, `AM_FCFLAGS`, `AM_CFLAGS`, and `CFLAGS` are strengthened; powerpc64le Linux with 16-byte long double enables `have_real_17`; x86 Linux probes CET and appends `-fcf-protection -mshstk`; symbol versioning is tested with GNU and Solaris mapfile styles; "minimal" mode is currently hard-disabled; integer/real kind lists are fixed; and `SECTION_FLAGS` is set if `-ffunction-sections -fdata-sections` works.
- Lines 6282-6948 begin Libtool support: find robust `SED`, `FGREP`, string printing command, GNU/non-GNU `ld`, probe `-mclear-hwcap`, discover `AS`, `AR`, `RANLIB`, and recheck whether make sets `$(MAKE)`.
- Lines 6977-8821 perform broad Libtool initialization: set Libtool macro version, find `ltmain.sh`, choose `NM` or `dumpbin`, detect name-lister interface, confirm symlink support, estimate max command-line length, check shell features, select object reload commands, find `OBJDUMP`, classify dependent-library checking by host OS, detect clang and `llvm-config`, discover LTO archive plugin options for `ar`/`ranlib`, set static archive commands, and validate the `nm` global-symbol parsing pipeline.
- Lines 8827-9092 parse `--enable-libtool-lock`, adjust `LD` for ABI-specific HPUX, IRIX, Linux/kFreeBSD, SCO, and Solaris cases, set `need_locks`, and enter Darwin/Rhapsody tool discovery, ending just after the prefixed `dsymutil` result is emitted.

## State and Generated Outputs

- Package identity is fixed as `PACKAGE_NAME='GNU Fortran Runtime Library'`, `PACKAGE_TARNAME='libgfortran'`, and `PACKAGE_VERSION='0.3'`. These are emitted to `confdefs.h`.
- Core shell state includes `SHELL`, `CONFIG_SHELL`, `PATH_SEPARATOR`, `IFS`, `as_me`, `as_myself`, `as_echo`, `as_echo_n`, `as_ln_s`, `as_mkdir_p`, `as_dirname`, `as_basename`, `as_expr`, and cleanup variables such as `ac_clean_files`.
- Configure mode state includes `prefix`, `exec_prefix`, directory variables, `program_transform_name`, `silent`, `srcdir`, `cache_file`, `no_create`, `no_recursion`, and `ac_configure_args`.
- Target/build state includes canonical and noncanonical `build`, `host`, `target`, their `*_cpu`, `*_vendor`, `*_os` components, `cross_compiling`, `ac_tool_prefix`, `build_subdir`, `build_libsubdir`, `host_subdir`, `target_subdir`, `multi_basedir`, and `LIBGFOR_IS_NATIVE`.
- Compiler/probe state includes `CC`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GCC`, `EXEEXT`, `OBJEXT`, `gcc_no_link`, `ac_cv_*` cache variables, `ac_header_list`, and `ac_func_list`.
- Automake state includes `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `STRIP`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `MAINTAINER_MODE_TRUE/FALSE`, `AMDEP_TRUE/FALSE`, `CCDEPMODE`, and fast-dependency conditionals.
- Libgfortran-specific state visible here includes `AM_FCFLAGS`, `AM_CFLAGS`, `HAVE_REAL_17_TRUE/FALSE`, `CET_FLAGS`, `LIBGFOR_USE_SYMVER_*`, `LIBGFOR_MINIMAL_*`, `LIBGOMP_CHECKED_INT_KINDS`, `LIBGOMP_CHECKED_REAL_KINDS`, `SECTION_FLAGS`, `HWCAP_LDFLAGS`, `HAVE_HWCAP_TRUE/FALSE`, `toolexecdir`, and `toolexeclibdir`.
- Libtool state includes `LD`, `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `AS`, `AR`, `AR_FLAGS`, `RANLIB`, `NM`, `DUMPBIN`, `OBJDUMP`, `max_cmd_len`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `LTCC`, `LTCFLAGS`, `lt_cv_sys_global_symbol_pipe`, `enable_libtool_lock`, and `need_locks`.
- Side effects in the build directory include temporary `conftest*`, `confdefs.h`, `config.log`, optional cache file creation, a touched `libgfortran.spec`, and `ac_config_commands` entries for `default-1` and `depfiles`.

## Dependencies

- The script depends on POSIX-like shell behavior but contains extensive fallbacks for older Bourne shells, zsh quirks, MSYS/DJGPP behavior, nonstandard `echo`, and non-GNU utilities.
- It requires GCC tree auxiliary scripts under `srcdir`, `srcdir/..`, or `srcdir/../..`: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh`.
- Host tools discovered or required in this chunk include `hostname`, `uname`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `rm`, `mkdir`, `strip`, `ld`, `as`, `ar`, `ranlib`, `nm`, `objdump`, optional `dumpbin`, optional `llvm-config`, and platform tools such as `/usr/bin/file`, `sysctl`, or `sysconfig`.
- Compiler tests depend on the selected C compiler's ability to preprocess, compile, link, and sometimes run `conftest` programs. If link tests are impossible, `gcc_no_link=yes` forces cross-compiling behavior and later link probes call `as_fn_error` if they are attempted.
- Libgfortran install path logic depends on GCC compiler driver support for `-print-multi-os-directory`.
- CET and long-double tests depend on GCC/assembler target macros and instruction support. Symbol versioning depends on linker mapfile syntax and shared-library link support.
- LTO plugin discovery depends on compiler driver `--print-file-name` or `--print-prog-name`, optional `llvm-config --libdir`, and `ar`/`ranlib` accepting `--plugin`.

## Risks and Invariants

- This is generated shell code; local edits to the script can be overwritten by regenerating from Autoconf/Automake/Libtool sources. Behavioral fixes normally belong in the corresponding `.m4` or `configure.ac` inputs.
- Many probes write and delete broad `conftest*` names in the current build directory. Interrupt handling tries to clean these, but unexpected external files matching these patterns would be at risk during configure execution.
- Cache consistency is strict for precious variables. Reusing `config.cache` after changing `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, `FC`, or `FCFLAGS` can abort with a "run make distclean and/or rm cache" error.
- The `gcc_no_link` state is a major control-flow switch. Once link tests are prohibited, helpers like `ac_fn_c_check_func` and several Libtool/libgfortran feature probes intentionally error if invoked.
- `cross_compiling=maybe` is used as a transitional state for host mismatch or multilib cases. Later run tests may turn it into `yes` or error if compiled programs cannot run and `--host` was not supplied.
- The script intentionally modifies `CFLAGS` for feature probes and then restores or resets it. One visible comment calls the `-ffunction-sections -fdata-sections` restoration path "suspicious"; if `CFLAGS` was initially unset, that probe clears `CFLAGS` after testing.
- The HWCAP probe sets `LDFLAGS="$LFLAGS -mclear-hwcap"` using `LFLAGS`, not `LDFLAGS`, in this generated script section. If `LFLAGS` is unset, this drops the saved linker flags for the probe, then restores `LDFLAGS` afterward.
- Libtool tool discovery repeatedly reuses and mutates `AR`, `RANLIB`, `LD`, and plugin options. A failed plugin trial clears plugin state; a successful one may append `--plugin` to archive tools if they support it.
- Several host-specific branches assume `/usr/bin/file` output formats to decide ABI-specific linker flags. Misclassification can produce incorrect `LD` emulation options for multilib or cross builds.
- `srcdir` and current directory names with unsafe characters are rejected early; whitespace in `pwd` is warned against for Libtool rather than universally rejected.

## Unresolved Cross-Chunk References

- The chunk stops inside Darwin/Rhapsody Libtool setup. Unprefixed `dsymutil` fallback, `nmedit`, `lipo`, `otool`, `otool64`, Darwin `@rpath` handling, and later shared-library rules continue after line 9092.
- The seeded `ac_header_list` and `ac_func_list` include many libgfortran runtime capabilities, but the actual bulk header/function checks for entries such as `sys/random.h`, `getentropy`, `strtof128`, locale APIs, and file/time/process APIs occur later.
- `FC`/`FCFLAGS` are declared precious and Fortran compile/link helpers are defined, but Fortran compiler discovery and Fortran-specific runtime checks are outside this visible range.
- Quadmath, pthread, CAF/shared-memory, IEEE/FPU, large-file, math-library, and final `config.status` generation are advertised by variables/options here but are not resolved in this chunk.
- The Automake conditionals set in this chunk are only consumed when `config.status` substitutes generated Makefiles later in the script.
- `ac_config_commands` records `default-1` and `depfiles`, but the command bodies that execute these entries are generated later.


### chunk_c88aec14b26b_0002 lines 9093-17459

# Chunk Research: chunk_c88aec14b26b_0002

Source: `sources/gcc/libgfortran/configure`
Line range: 9093-17459

## Scope

This chunk is generated Autoconf/libtool shell code in `libgfortran`'s `configure` script. It begins in the fallback, non-prefixed Darwin tool lookup for `dsymutil` and runs through most of the C and Fortran libtool configuration machinery, `LIBM` and host flags setup, GNU Fortran compiler discovery and validation, large-file feature checks, basic integer pointer type checks, header probing, and the start of `gstdint.h` fallback size detection. The chunk ends in the middle of the `sizeof(char)` fallback branch.

## APIs and Probes

- Program lookup APIs/macros:
  - Uses Autoconf-style cached variables such as `ac_cv_prog_ac_ct_DSYMUTIL`, `ac_cv_prog_NMEDIT`, `ac_cv_prog_LIPO`, `ac_cv_prog_OTOOL`, `ac_cv_prog_OTOOL64`, and `ac_cv_prog_FC`.
  - Searches `$PATH` with `as_fn_executable_p`, `$PATH_SEPARATOR`, and `$ac_executable_extensions`.
  - Falls back to no-op `:` for missing Darwin tools such as `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, and `OTOOL64`.
- Compile/link test APIs:
  - Uses `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_fc_try_compile`, `ac_fn_fc_try_link`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, and `ac_fn_c_compute_int`.
  - Writes temporary `conftest.$ac_ext` sources and cleans `conftest*`, object files, executables, error files, and platform side effects such as `conftest.dSYM`.
  - Guards forbidden link tests with `if test x$gcc_no_link = xyes; then as_fn_error ...`.
- Libtool-facing APIs/variables:
  - Establishes `LIBTOOL_DEPS`, `LIBTOOL`, `objdir`, `LT_OBJDIR`, `ofile=libtool`, `can_build_shared`, `libext`, `compiler_DEFAULT`, and many untagged and `FC`-tagged libtool variables.
  - Computes command templates such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `export_symbols_cmds`, `whole_archive_flag_spec`, `old_archive_cmds`, and their `_FC` variants.
  - Configures hardcoding and relink behavior through `hardcode_*`, `runpath_var`, `shlibpath_var`, `shlibpath_overrides_runpath`, `hardcode_action`, and `enable_fast_install`.
- Library and system feature APIs:
  - Checks `dlfcn.h`, dynamic loading functions/libraries (`dlopen`, `shl_load`, `dld_link`, `-ldl`, `-ldld`, `-lsvld`), and self-`dlopen` behavior when enabled.
  - Computes `LIBM` by platform, checking `_mwvalidcheckl` in `-lmw` for NCR System V and `cos` in `-lm` elsewhere.
  - Checks large-file support via compiler flags, `_FILE_OFFSET_BITS`, and `_LARGE_FILES`.
  - Checks `off_t`, `intptr_t`, `uintptr_t`, `ptrdiff_t`, the configured `ac_header_list`, and candidate integer headers for `gstdint.h`.

## Control Flow

- Darwin tool discovery continues from the previous chunk. For each tool, the script first tries a triplet-prefixed name when `ac_tool_prefix` is set, then this chunk falls back to the unprefixed tool and warns once if cross-compiling with an unprefixed cross tool.
- Darwin linker probes test:
  - `-single_module` by building `libconftest.dylib`.
  - `-exported_symbols_list` through a C link test.
  - `-force_load` by creating `libconftest.a`, linking it, and grepping the resulting binary.
  Results feed `_lt_dar_single_mod`, `_lt_dar_export_syms`, `_lt_dsymutil`, and `_lt_dar_allow_undefined`.
- Libtool option parsing handles `--enable-shared`, `--enable-static`, `--with-pic`, and `--enable-fast-install`, including package-list forms of shared/static enablement.
- The untagged C libtool path initializes compiler/linker defaults, detects PIC/static/`-c -o` support, determines lock safety for parallel builds, and then runs a large `case $host_os` matrix to decide whether shared libraries can be built and how.
- Dynamic linker characterization sets naming/versioning/search-path behavior per platform, then computes whether library paths are hardcoded immediately, by relink, or unsupported. This also changes `enable_fast_install`.
- Optional dlopen support is configured only if `enable_dlopen=yes`; otherwise dlopen-related feature variables remain `unknown`.
- After C libtool setup, this chunk configures `LIBM`, Windows `lt_host_flags`, Darwin `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, and then switches into Fortran mode.
- Fortran setup discovers `gfortran`, reports compiler version, checks whether it is GNU Fortran by compiling a preprocessed `.F` file that requires `__GNUC__`, sets default `FCFLAGS`, and sets `GFC`.
- The `FC` libtool tag mirrors much of the C libtool flow with `_FC` variables: dependency extraction from verbose link output, PIC/static/`-c -o` tests, shared library command selection, dynamic linker characterization, and hardcode action computation.
- After restoring `CC`/`GCC` and C mode, the script sets `extra_ldflags_libgfortran=-Wl,-single_module` for Darwin 4-7, then requires a working GNU Fortran compiler by compiling a small program with a constant `sin` expression.
- The final section starts C feature checks for large files, types, headers, and integer-width support. The chunk ends during the `SIZEOF_CHAR` fallback computation.

## State Mutations

- Tool variables set or normalized in this chunk include `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `MAGIC_CMD`, `FC`, `GFC`, `LIBM`, `lt_host_flags`, and `extra_ldflags_libgfortran`.
- Cache variables populated include many `ac_cv_*` and `lt_cv_*` entries for tools, headers, compiler options, linker features, dynamic loader behavior, libraries, type availability, large-file settings, and integer header capabilities.
- `confdefs.h` receives generated defines including `HAVE_DLFCN_H`, `LT_OBJDIR`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, replacement definitions for missing `off_t`, `intptr_t`, and `uintptr_t`, plus `HAVE_INTPTR_T`, `HAVE_UINTPTR_T`, `HAVE_PTRDIFF_T`, and `HAVE_<header>` entries.
- Global libtool state is repeatedly initialized and refined:
  - Untagged C variables: `archive_cmds`, `archive_expsym_cmds`, `allow_undefined_flag`, `hardcode_*`, `whole_archive_flag_spec`, `dynamic_linker`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `sys_lib_*`, `enable_shared`, `enable_static`, `enable_fast_install`.
  - Fortran-tag variables: matching `_FC` forms plus dependency variables `predep_objects_FC`, `postdep_objects_FC`, `predeps_FC`, `postdeps_FC`, `compiler_lib_search_path_FC`, and `compiler_lib_search_dirs_FC`.
- The script temporarily switches language context between C and Fortran by changing `ac_ext`, `ac_compile`, `ac_link`, and `ac_compiler_gnu`.
- It appends `libtool` to `ac_config_commands`.

## Dependencies

- Shell and Autoconf runtime helpers from earlier chunks: `$as_echo`, `$as_echo_n`, `as_fn_executable_p`, `as_fn_error`, `as_tr_sh`, `as_tr_cpp`, `ac_fn_*`, `ac_includes_default`, and compiler/link templates.
- Build tools and commands: `$CC`, `$FC`, `$GFORTRAN`, `$LD`, `$AR`, `$RANLIB`, `$NM`, `$OBJDUMP`, `$STRIP`, `$GREP`, `$EGREP`, `$SED`, `$ECHO`, `$RM`, `awk`, `diff`, `expr`, `sort`, `uniq`, `strings`, `dump`, `file`, `ldconfig`, and Darwin-specific tools when present.
- Platform variables and inputs: `$host`, `$host_os`, `$host_cpu`, `$host_vendor`, `$host_alias`, `$target`, `$with_cross_host`, `$with_multisubdir`, `$MACOSX_DEPLOYMENT_TARGET`, `$HPUX_IA64_MODE`, `$PATH`, `$PATH_SEPARATOR`, `$LDFLAGS`, `$CFLAGS`, `$CPPFLAGS`, `$FCFLAGS`, `$LIBS`, `$enable_*`, and `$with_pic`.
- Libtool macro context from prior generated code: `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, `global_symbol_pipe`, `reload_cmds`, `old_archive_cmds`, `need_locks`, and Darwin helper values such as `wl`/`single_module`.

## Risks and Edge Cases

- This is generated configure code with duplicated C and `FC` libtool blocks; small manual edits risk desynchronizing tagged and untagged behavior.
- Many probes execute compiler/linker commands and inspect warning output. Toolchains that emit unexpected diagnostics can cause feature detection to fail even when the feature works.
- Cross builds are fragile in this chunk:
  - Unprefixed tool fallbacks are accepted with only a warning.
  - Runtime checks such as self-`dlopen` are reduced to `cross`.
  - Link tests are fatal after `GCC_NO_EXECUTABLES`.
- Some paths use host files such as `/etc/ld.so.conf`, `/usr/libexec/ld.so`, `/usr/bin/objformat`, and AIX `dump`, so results depend on the build host filesystem.
- Darwin behavior depends on deployment target and host OS version. `@rpath` is disabled for pre-10.5 targets and forced on for macOS 10.11+/Darwin 15+ defaults; earlier Darwin also gets `-single_module` for libgfortran.
- The script conditionally mutates shared/static defaults on AIX and when shared support is unavailable; downstream Makefile/libtool output depends on these side effects.
- The chunk ends mid-test for `sizeof(char)`, so the observed state at line 17459 is incomplete until the next chunk completes the `ac_cv_sizeof_char` branch and likely continues manual integer typedef generation for `gstdint.h`.

## Unresolved Cross-Chunk References

- The first line of this chunk is inside a broader Darwin tool-detection block. The prefixed `DSYMUTIL` lookup and earlier tool initialization are in the previous chunk.
- Variables such as `ltmain`, `compiler`, `GCC`, `LD`, `AR_FLAGS`, `reload_flag`, `reload_cmds`, `old_archive_cmds`, `ac_header_list`, `enable_dlopen`, `enable_darwin_at_rpath`, and several Darwin helper variables are defined or introduced before this range.
- `ac_config_commands="$ac_config_commands libtool"` is recorded here, but the actual `libtool` config command body and output generation are outside this chunk.
- The `gstdint.h` decision tree starts here but is not complete. This range reaches the `sizeof(char)` check at line 17459 and leaves the rest of that check plus any subsequent integer typedef/config header generation to the next chunk.


### chunk_62ccfb827d0c_0003 lines 17460-29682

# Chunk Research: chunk_62ccfb827d0c_0003

Source path: `sources/gcc/libgfortran/configure`
Line range: 17460-29682

## Scope

This chunk is a generated Autoconf shell-script segment for libgfortran configuration. It begins inside the tail of the `sizeof(char)` probe, then completes fixed-width integer compatibility setup, config-header feature checks, pthread and CAF shared-memory detection, `strerror_r` signature checks, and a large generated sequence of math-library symbol probes.

The requested range ends inside the `powf128` probe, so the final test in this chunk is syntactically incomplete and continues in the next chunk.

## APIs And Outputs

- Writes config macros to `confdefs.h`, including `SIZEOF_CHAR`, `HAVE_STRUCT_STAT_ST_BLKSIZE`, `HAVE_STRUCT_STAT_ST_BLOCKS`, `HAVE_STRUCT_STAT_ST_RDEV`, pthread-related macros, `HAVE_STRERROR_R`, `HAVE_STRERROR_R_2ARGS`, `HAVE_LIBM`, hundreds of `HAVE_*` math-function macros, `HAVE_REAL_17`, Power `HAVE___*IEEE128` macros, inline builtin fallback macros, and visible `_Float128`/`f128` math macros through `HAVE_NEXTAFTERF128`.
- Registers `gstdint.h` in `ac_config_commands`, after deriving fallback integer typedef choices for generated stdint support.
- Mutates configure substitution variables such as `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`, `CAF_SHMEM_CFLAGS`, `CAF_SHMEM_LIBS`, `ENABLE_CAF_SHMEM_TRUE`, and `ENABLE_CAF_SHMEM_FALSE`.
- Adds `-lm` to `LIBS` when `sin` is found in `libm`.
- Uses Autoconf cache variables heavily: `ac_cv_*`, `ax_cv_PTHREAD_*`, and `gcc_cv_math_func_*`.

## Control Flow

- Lines 17460-17535 finish the `sizeof(char)` result path, define `SIZEOF_CHAR`, and derive fallback type names for `int8_t`, `int16_t`, `int32_t`, optional `int64_t`, and `intptr_t` from earlier `ac_cv_sizeof_*` results.
- Lines 17539-17568 test selected `struct stat` members and emit corresponding `HAVE_STRUCT_STAT_*` macros.
- Lines 17571-17747 special-case newlib cross builds for `mips*` and `nvptx*`. When `hardwire_newlib=1`, the script assumes several libc functions exist and defines them directly; otherwise it iterates over `ac_func_list` with `ac_fn_c_check_func`.
- Lines 17753-18466 run AX_PTHREAD-style detection. The script first honors user-provided `PTHREAD_CFLAGS`/`PTHREAD_LIBS`, then tries platform-specific pthread flags and libraries, handles Clang `-pthread` warning behavior, checks joinable pthread attributes, Solaris special flags, `PTHREAD_PRIO_INHERIT`, and AIX `_r` compiler variants. A successful pthread probe enables `caf_shmem`.
- Lines 18421-18460 add an extra CAF shared-memory compile check for process-shared pthread mutex and condition-variable attributes. Failure disables `enable_caf_shmem`.
- Lines 18468-18511 compile-test two `strerror_r` forms, defining either the 3-argument or 2-argument availability macros if accepted with implicit declarations treated as errors.
- Lines 18513-26244 check `sin` in `-lm`, then perform repetitive C99 and IEEE math symbol probes. Each visible probe links a conftest that includes `<complex.h>` and `<math.h>` when available, assigns the target function to a function pointer, caches the result, and emits `HAVE_<FUNC>` if successful.
- Lines 26246-27110 add the `GFORTRAN_C99_1.1` complex inverse function probes: `cacos*`, `casin*`, and `catan*` variants.
- Lines 27111-28045 run only when `have_real_17=yes`; they define `HAVE_REAL_17` and probe Power/glibc-style `_Float128` symbols named `__acoshieee128`, `__acosieee128`, `__asinhieee128`, `__asinieee128`, `__atan2ieee128`, `__atanhieee128`, `__atanieee128`, `__coshieee128`, `__cosieee128`, `__erfieee128`, `__expieee128`, `__fabsieee128`, `__jnieee128`, `__log10ieee128`, `__logieee128`, `__powieee128`, `__sinhieee128`, `__sinieee128`, `__sqrtieee128`, `__tanhieee128`, `__tanieee128`, and `__ynieee128`.
- Lines 28047-28089 perform an AIX-specific fallback check for `__clog` in `-lm`, defining `HAVE_CLOG` if present.
- Lines 28094-28272 check inline GCC builtins only when normal functions are missing: `__builtin_copysign`, `__builtin_copysignl`, `__builtin_fabs`, and `__builtin_fabsl`.
- Lines 28278-29682 start `_Float128`/libquadmath-style `f128` function probes, from `acosf128` through an incomplete `powf128` test.

## State And Data Effects

- This chunk is configure-time shell code; it does not define runtime libgfortran functions directly.
- Its persistent effects are generated config macros, substituted Makefile variables, and updated configure cache state.
- `LIBS` is restored around most temporary link checks but intentionally retains `-lm` after `HAVE_LIBM` succeeds.
- `CFLAGS`, `LIBS`, `CC`, `ac_link`, and related compiler variables are repeatedly saved, modified for a probe, and restored. The pthread and Clang warning checks are especially stateful because they temporarily alter both `CFLAGS` and the link command.
- `enable_caf_shmem` is derived in two phases: baseline pthread availability first, then process-shared pthread API usability.

## Dependencies

- Relies on Autoconf helper functions and variables defined earlier: `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_check_func`, `ac_fn_c_check_member`, `as_fn_error`, `as_fn_executable_p`, `$as_echo`, `$as_tr_cpp`, `$as_tr_sh`, and compiler command templates.
- Depends on earlier probes for `ac_cv_sizeof_char`, `ac_cv_sizeof_int`, `ac_cv_sizeof_short`, `ac_cv_sizeof_long`, `ac_cv_sizeof_void_p`, `ac_cv_type_uint64_t`, `ac_cv_type_u_int64_t`, `ac_cv_type_uintptr_t`, and related stdint/header decisions.
- Depends on externally supplied or earlier configure variables including `host`, `host_os`, `with_newlib`, `GCC`, `CC`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `PTHREAD_CC`, `ac_func_list`, `long_double_math_on_this_cpu`, `have_real_17`, and `gcc_no_link`.
- Uses system headers and libraries visible to the configure compiler: `<pthread.h>`, `<string.h>`, `<locale.h>`, `<complex.h>`, `<math.h>`, `libm`, and platform pthread libraries or compiler flags.
- The emitted macros are consumed later by generated `config.h`, `gstdint.h`, libgfortran source conditionals, and Makefile conditionals.

## Risks And Invariants

- This generated script performs many link tests; any path with `gcc_no_link=yes` will error if it reaches link-only probes. Cross builds rely on the newlib hardwire path or cache pre-seeding to avoid impossible executable/link checks.
- The newlib shortcut assumes libc functions are available and may overstate capabilities on nonstandard newlib targets. It also conditionally assumes `strtold` only when long-double math is expected.
- Pthread detection is order-sensitive. The candidate flags are deliberately arranged to avoid known broken libraries and platform quirks; changing the order can select a subtly wrong pthread implementation.
- CAF shared-memory support requires more than pthread linkage. It is disabled unless process-shared mutex and condition attributes compile with the selected pthread flags.
- The math checks verify symbol linkability, not semantic correctness. A platform may provide weak, stubbed, non-IEEE, or differently rounded implementations that still satisfy these probes.
- The function-pointer cast pattern avoids type-specific prototypes but can hide signature mismatches. It is standard for this generated configure style, but it is not a precise API conformance test.
- The Power `__*ieee128` checks declare each function with a single `_Float128` argument, even for names such as `__atan2ieee128` and `__powieee128` that normally suggest two-argument math. This chunk only reports the visible generated test shape; whether companion logic compensates is outside this range.
- The requested line range cuts the `powf128` conftest immediately after the visible includes, so that probe cannot be evaluated from this chunk alone.

## Unresolved Cross-Chunk References

- The beginning of the `sizeof(char)` probe and earlier stdint/header decisions are before this chunk.
- The full `ac_func_list` contents are defined before this range.
- Consumers of `ENABLE_CAF_SHMEM_*`, `CAF_SHMEM_CFLAGS`, and `CAF_SHMEM_LIBS` are in generated Makefile/config output outside this chunk.
- The `powf128` probe body, result handling, and subsequent `_Float128` math probes continue after line 29682.
- The final config generation that turns `confdefs.h` and substitutions into output files is later in `configure`.


### chunk_043918ee57dc_0004 lines 29683-35759

# Chunk Research: chunk_043918ee57dc_0004

Source path: `sources/gcc/libgfortran/configure`
Line range: 29683-35759

## Scope

This chunk covers the final part of the generated `libgfortran` `configure` script. It begins in the middle of the `_Float128` math-library probing block, continues through target/runtime capability checks, computes libquadmath and IEEE-60559 configuration state, then writes and runs the generated `config.status` script. The chunk ends at configure completion and final warning emission for unrecognized options.

## APIs and Feature Probes

The opening section is a sequence of Autoconf link probes for `_Float128` and complex `_Float128` math entry points. Each probe uses the same API pattern:

- Check an Autoconf cache variable named `gcc_cv_math_func_<name>`.
- Reject link tests if `gcc_no_link=yes`.
- Generate `conftest.$ac_ext` with conditional includes for `complex.h` and `math.h`.
- Force a symbol reference through `int (*ptr)() = (int (*)())<name>;`.
- Run `ac_fn_c_try_link`.
- Define `HAVE_<UPPERCASE_NAME>` in `confdefs.h` on success.

The line range starts after the beginning of the `powf128` probe, so the chunk only contains the tail of that check and the `HAVE_POWF128` definition path. It then fully covers probes for:

- `cpowf128`, `roundf128`, `lroundf128`, `llroundf128`, `scalbnf128`
- `sinf128`, `csinf128`, `sinhf128`, `csinhf128`
- `sqrtf128`, `csqrtf128`, `tanf128`, `ctanf128`, `tanhf128`, `ctanhf128`
- `truncf128`, `erff128`, `erfcf128`
- Bessel-family functions `j0f128`, `j1f128`, `jnf128`, `y0f128`, `y1f128`, `ynf128`
- Gamma functions `tgammaf128`, `lgammaf128`
- Inverse complex functions `cacosf128`, `cacoshf128`, `casinf128`, `casinhf128`, `catanf128`, `catanhf128`

After the math probes, this chunk checks filesystem and target runtime behavior:

- Reliable `stat`: native execution creates `foo` and `bar`, compares `st_dev` and `st_ino`, and defines `HAVE_WORKING_STAT` when distinct files produce distinct identities. Cross builds assume unreliable `stat` on MinGW and reliable elsewhere.
- `__mingw_snprintf`: link probe against an explicit `extern int __mingw_snprintf(char *, size_t, const char *, ...);`, defining `HAVE_MINGW_SNPRINTF` when present.
- GNU libc `feenableexcept` in `-lm`: temporary `LIBS="-lm $LIBS"` link probe defines `HAVE_FEENABLEEXCEPT`.
- `clock_gettime` in `-lrt`: only runs when `ac_cv_func_clock_gettime=no`; it defines `HAVE_CLOCK_GETTIME_LIBRT` but intentionally does not permanently add `-lrt`, because libgfortran can use a weak reference.
- SysV/Solaris floating-point exception APIs: probes `fpsetmask`, types `fp_except`, `fp_except_t`, `fp_rnd`, `fp_rnd_t`, functions `fpsetsticky`, `fpresetsticky`, AIX functions `fp_trap` and `fp_enable`.
- `_SOFT_FLOAT`: compile probe sets shell state `have_soft_float=yes` if the preprocessor symbol exists.
- POSIX `getpwuid_r`: only if `ac_cv_func_getpwuid_r=yes`, link-checks the five-argument POSIX signature and defines `HAVE_POSIX_GETPWUID_R`.
- Compiler/linker attributes and builtins: probes hidden visibility, `__attribute__((alias))`, `__atomic_fetch_add`/`__atomic_add_fetch`, `#pragma weak`, and weakref.
- Target file semantics: can unlink an open file, and whether native text writes produce CRLF when read with `O_BINARY`. Cross builds special-case MinGW.
- x86 code-generation feature flags: compile probes for `-mavx`, `-mavx2`, `-mavx512f`, `-mfma -mno-fma4`, `-mfma4 -mno-fma`, and `-mavx -mprefer-avx128`, defining `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128` as applicable.

## Libquadmath and `_Float128` Control Flow

The chunk synthesizes `have_iec_60559_libc_support` from earlier and current probes. It requires both string conversion support from earlier chunks (`ac_cv_func_strtof128=yes` and `ac_cv_func_strfromf128=yes`) and representative math coverage from this chunk (`gcc_cv_math_func_sinf128=yes` and `gcc_cv_math_func_cacosf128=yes`).

`--enable-libquadmath-support` is normalized through `ENABLE_LIBQUADMATH_SUPPORT` and `enable_libquadmath_support`:

- If the user sets it to `no`, `_Float128` support via libquadmath is disabled.
- If the user sets or defaults it to `default`, libgfortran may prefer libc IEC-60559 support when available.
- If not specified and libc does not provide the required IEC-60559 surface, the default is to use libquadmath.

The `_Float128` usability check is gated by `enable_libquadmath_support != no`. It initializes `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, and `USE_IEC_60559`. The conftest rejects LoongArch with a preprocessor error, exercises `_Float128`, `_Complex _Float128`, `__float128`, `__builtin_huge_valf128`, and both `F128` and `Q` literals. If `gcc_no_link=yes`, this falls back to a compile-only probe; otherwise it uses a link probe.

When `_Float128` is usable:

- `HAVE_FLOAT128` is always defined.
- `USE_IEC_60559` is defined only when libc support is complete, libquadmath support mode is `default`, and `_Float128` is usable.
- The script probes linker support for Solaris-style `-zignore/-zrecord`, then GNU-style `--as-needed/--no-as-needed`.
- It inspects `$FC -static-libgfortran -###` output to determine how static libgfortran is expressed and builds a matching `LQUADMATH` spec for `-Bstatic/-Bdynamic`, `-bstatic/-bdynamic`, `-aarchive_shared/-adefault`, or direct `libquadmath.a%s`.
- `LIBQUADSPEC` wraps `LQUADMATH` in as-needed flags where possible.
- If not using libc IEC-60559 support, it prefers an in-tree `../libquadmath/libquadmath.la` and include path, otherwise falls back to `-lquadmath`.

If `_Float128` is not usable, `USE_IEC_60559` is reset to `no`.

## Host Configuration and Makefile State

The chunk sources `${srcdir}/configure.host`, then reports and propagates host-dependent FPU state:

- `fpu_host` becomes `FPU_HOST_HEADER=config/${fpu_host}.h`.
- `ieee_support` drives Automake conditionals `IEEE_SUPPORT_TRUE` and `IEEE_SUPPORT_FALSE`.
- `ieee_flags` becomes `IEEE_FLAGS`.
- `tmake_file` is filtered to existing files under `${srcdir}/config` and rewritten as Makefile-relative `$(srcdir)/config/<file>` references.

This section relies on shell variables assigned by `configure.host`, not defined in this chunk. Those values control whether IEEE modules are built and which target-specific FPU header and make fragments the generated build uses.

The chunk also handles `--with-gcc-major-version-only`. If enabled, `get_gcc_base_ver` becomes a `sed` command that strips the GCC version to the major component; otherwise it is `cat`.

## Generated `config.status`

The final third of the chunk is generated Autoconf machinery. It performs these steps:

- Writes the cache twice: once before adding output files and again after setting `ac_config_files="$ac_config_files Makefile libgfortran.spec"`.
- Normalizes `prefix`, `exec_prefix`, `DEFS`, `LIBOBJS`, and `LTLIBOBJS`.
- Verifies Automake conditionals are defined: `MAINTAINER_MODE`, `AMDEP`, `am__fastdepCC`, `HAVE_REAL_17`, symbol-versioning conditionals, `LIBGFOR_MINIMAL`, `HAVE_HWCAP`, `ENABLE_DARWIN_AT_RPATH`, `ENABLE_CAF_SHMEM`, `IEEE_SUPPORT`, and `HAVE_AVX128`.
- Creates `./config.status`, writes M4sh initialization helpers, and appends command-line parsing for `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, quiet mode, and explicit target tags.
- Embeds initialization commands carrying build and tool variables such as `srcdir`, `host`, `target`, `with_multisubdir`, `CONFIG_SHELL`, `CC`, `CXX`, `GFORTRAN`, `GDC`, and dependency-tracking state.
- Emits libtool variable quoting setup for the default C tag and the `FC` tag.
- Defines config targets for `config.h`, `default-1`, `depfiles`, `libtool`, `gstdint.h`, `Makefile`, and `libgfortran.spec`.
- Generates substitution machinery for `CONFIG_FILES`, including `subs.awk`, `VPATH` neutralization for in-tree builds, datarootdir compatibility warnings, and file creation.
- Generates header machinery from `confdefs.h` into `defines.awk`, then creates `config.h` and timestamp files.
- Executes command targets:
  - `default-1`: runs top-level multilib support from `${multi_basedir}/config-ml.in` when `Makefile` is generated.
  - `depfiles`: creates missing Automake dependency include files.
  - `libtool`: writes the libtool script from configured libtool variables and `ltmain.sh`, including the `FC` tag configuration.
  - `gstdint.h`: emits a generated fallback/stdint compatibility header based on cached type/header results.
- Exits `config.status` successfully, then the outer `configure` invokes it unless `no_create=yes`.
- Restores logging and emits warnings for unrecognized options when option checking is enabled.

## State Mutated

Primary `confdefs.h` macros defined in this chunk include the `HAVE_*F128` math macros, `HAVE_WORKING_STAT`, `HAVE_MINGW_SNPRINTF`, `USE_IEC_60559`, `HAVE_FLOAT128`, `HAVE_FEENABLEEXCEPT`, `HAVE_CLOCK_GETTIME_LIBRT`, floating-point API/type macros, `HAVE_POSIX_GETPWUID_R`, visibility/alias/atomic/weak support macros, file semantic macros, CRLF and SIMD/FMA macros.

Important shell/cache variables set or consumed include:

- `gcc_cv_math_func_*` for `_Float128` math functions
- `libgfor_cv_have_working_stat`, `libgfor_cv_have_mingw_snprintf`, `libgfor_cv_have_float128`, `libgfor_cv_have_as_needed`
- `have_iec_60559_libc_support`, `ENABLE_LIBQUADMATH_SUPPORT`, `enable_libquadmath_support`, `USE_IEC_60559`
- `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, `LQUADMATH`
- `have_feenableexcept`, `have_fpsetmask`, `have_fpsetsticky`, `have_fpresetsticky`, `have_fp_trap`, `have_fp_enable`, `have_soft_float`
- `FPU_HOST_HEADER`, `IEEE_SUPPORT_TRUE`, `IEEE_SUPPORT_FALSE`, `IEEE_FLAGS`, `tmake_file`
- `HAVE_AVX128_TRUE`, `HAVE_AVX128_FALSE`
- `ac_config_files`, `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`

Temporary files and generated artifacts include `conftest.*`, `foo`, `bar`, `testfile`, `conftest.cmd`, `confcache`, `config.status`, `Makefile`, `libgfortran.spec`, `config.h`, `libtool`, and `gstdint.h`. Most `conftest.*` artifacts are removed immediately; output artifacts are created through `config.status`.

## Dependencies

This chunk depends heavily on earlier configure initialization:

- Autoconf helpers such as `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_try_run`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, `as_fn_error`, and `as_fn_append`.
- Tool variables such as `CC`, `FC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `SHELL`, `AWK`, `SED`, `GREP`, `EGREP`, `FGREP`, `RM`, `MKDIR_P`, `INSTALL`, `ECHO`, and libtool substitution variables.
- Cache variables from earlier chunks, especially `ac_cv_func_strtof128`, `ac_cv_func_strfromf128`, `ac_cv_func_clock_gettime`, `ac_cv_func_getpwuid_r`, integer type/header cache variables used by `gstdint.h`, and Automake/libtool conditionals checked before `config.status` generation.
- Source-tree files `${srcdir}/configure.host`, `${srcdir}/config/<tmake_file>`, `${multi_basedir}/config-ml.in`, `$ac_aux_dir/ltmain.sh`, and templates for `Makefile`, `libgfortran.spec`, and `config.h`.
- Target headers and libraries: `math.h`, `complex.h`, `stdio.h`, `sys/types.h`, `sys/stat.h`, `unistd.h`, `floatingpoint.h`, `ieeefp.h`, `pwd.h`, `fcntl.h`, `errno.h`, `stdlib.h`, `-lm`, `-lrt`, and optionally in-tree or system libquadmath.

## Risks and Edge Cases

The math-function probes only prove that a symbol can be linked, not that its prototype, ABI, exception behavior, rounding behavior, or IEC-60559 semantics are correct. The forced `int (*)()` cast is intentionally permissive and can hide prototype mismatches.

`have_iec_60559_libc_support` uses a small sentinel set: string conversion functions from earlier chunks plus `sinf128` and `cacosf128`. A libc could pass those probes while missing other `_Float128` functions checked here, or could expose symbols with incomplete semantics.

Several target-behavior probes execute test programs. Cross builds use hard-coded target heuristics, notably MinGW special cases for `stat`, unlinking open files, and CRLF. Those defaults may be wrong for unusual runtimes or compatibility layers.

The `_Float128` usability probe has target-specific policy embedded in generated code: LoongArch is rejected even if the compiler accepts `__float128`. Any change to LoongArch `_Float128` policy must be coordinated with the m4/source configure logic, not just this generated file.

The libquadmath spec inference parses `$FC -static-libgfortran -###` output with `grep` patterns. Driver-output format changes or localized diagnostics could select the generic `-lquadmath` path and lose static-link behavior.

The `--as-needed` probe temporarily forces `ac_c_werror_flag=yes` and mutates `LDFLAGS`; restoration appears local and explicit, but failures in surrounding generated shell code could leave diagnostic state misleading in `config.log`.

The SIMD/FMA checks are compile-only and use target flags directly in `CFLAGS`. They test compiler acceptance and builtin lowering, not whether the configured runtime should dispatch to those instructions safely on all target CPUs.

The generated `config.status` section writes executable shell scripts and generated headers through extensive quoting and substitution logic. Most behavior is standard Autoconf/Libtool machinery, but it is sensitive to newlines in cache variables, unusual file names, non-POSIX shell behavior, and missing templates.

## Unresolved Cross-Chunk References

The line range starts inside the `powf128` check. The beginning of that probe, including the initial `checking for powf128` emission and cache guard, is in the previous chunk.

The `_Float128` and libquadmath decision relies on `ac_cv_func_strtof128`, `ac_cv_func_strfromf128`, and likely earlier `_Float128` function probes not visible here. The broader list of math functions and the macro generation source should be checked in the preceding configure/configure.ac chunks.

Many conditionals verified near `config.status` generation are defined earlier: `MAINTAINER_MODE`, `AMDEP`, `am__fastdepCC`, `HAVE_REAL_17`, symbol-versioning conditionals, `LIBGFOR_MINIMAL`, `HAVE_HWCAP`, `ENABLE_DARWIN_AT_RPATH`, and `ENABLE_CAF_SHMEM`. This chunk only validates their existence.

`configure.host` is sourced in this chunk, but its contents are outside this source range. The meanings of `fpu_host`, `ieee_support`, `ieee_flags`, and `tmake_file` require that file.

The `config.status` output depends on substitution lists and templates prepared earlier in configure. This chunk writes the machinery and invokes it, but most substitution variable values originate before line 29683.

