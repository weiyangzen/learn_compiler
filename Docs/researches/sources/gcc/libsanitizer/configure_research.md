# Research: sources/gcc/libsanitizer/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3fa0bd25605c_0001: lines 1-9061
- chunk_fcc656ae99f2_0002: lines 9062-17382
- chunk_a45f1e90cadd_0003: lines 17383-20812

## Synthesized Findings

### chunk_3fa0bd25605c_0001 lines 1-9061

# Chunk Research: chunk_3fa0bd25605c_0001

Source path: `sources/gcc/libsanitizer/configure`  
Line range: 1-9061

## Overview

This chunk is the opening 9061 lines of the generated GNU Autoconf 2.69 `configure` script for GCC's `libsanitizer` directory. It covers shell bootstrap, option parsing, generated probe helper functions, cache/log setup, initial package and directory configuration, compiler discovery, Automake setup, C/C++/assembler dependency tracking, and the beginning/middle of Libtool initialization.

The code is almost entirely generated shell. Its "APIs" are shell variables, cache variables, helper functions, configure options, generated `confdefs.h` definitions, and output substitutions consumed later by `config.status`, generated Makefiles, and Libtool.

## APIs And Entry Points

- Script entry point: running `sources/gcc/libsanitizer/configure` under `/bin/sh` or a shell selected by `CONFIG_SHELL`.
- User-facing configure options parsed in this chunk include standard Autoconf directory options, `--build`, `--host`, `--target`, `--srcdir`, `--cache-file`, `--enable-multilib`, `--enable-version-specific-runtime-libs`, `--enable-dependency-tracking`, `--enable-silent-rules`, `--enable-maintainer-mode`, `--with-toolexeclibdir`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--disable-libtool-lock`, `--enable-darwin-at-rpath`, `--disable-werror`, `--with-gcc-major-version-only`, and `--enable-cet`.
- Environment override inputs include `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, `CXX`, `CXXFLAGS`, `CCC`, `CCAS`, `CCASFLAGS`, `CXXCPP`, `CONFIG_SITE`, `CONFIG_SHELL`, `SHELL`, `MAKE`, `INSTALL`, `STRIP`, `AWK`, `GREP`, `EGREP`, `FGREP`, `SED`, `LD`, `NM`, `DUMPBIN`, `OBJDUMP`, `AR`, `RANLIB`, `LLVM_CONFIG`, and Darwin tool overrides.
- Helper functions defined for later probes include `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`, `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `ac_fn_c_compute_int`, `ac_fn_c_check_type`, and `ac_fn_c_check_decl`.
- Output substitutions accumulated in `ac_subst_vars` include compiler/tool variables, Automake conditionals, Libtool variables, sanitizer support conditionals, and libbacktrace-related substitutions that are declared here but mostly resolved in later chunks.

## Control Flow

1. Lines 1-566 perform M4sh bootstrap: choose portable echo behavior, normalize shell mode, find the current script, sanitize environment variables, set locale, optionally re-exec with `CONFIG_SHELL`, and define portable shell helpers.
2. Lines 572-1370 initialize package identity and configure state, define installation directory defaults, parse command-line options, reject invalid or relative directory arguments, infer initial cross-compilation state, determine the source directory using `include/sanitizer/common_interface_defs.h`, and snapshot precious environment variables.
3. Lines 1371-1587 implement `--help`, `--help=recursive`, and `--version`, including libsanitizer-specific option text and recursive subdirectory help plumbing.
4. Lines 1588-2308 define generated C/C++ probe helper functions. These functions create `conftest.*`, run compilers/preprocessors/linkers, inspect outputs, and set cache variables.
5. Lines 2309-2687 open `config.log`, install traps for cleanup and logging, create `confdefs.h`, load site/cache files, and reject cache reuse if precious variables changed incompatibly.
6. Lines 2688-2788 begin the main body: set C probe commands, process multilib defaults, compute `multi_basedir`, add `default-1` config command, process `--enable-version-specific-runtime-libs`, and find auxiliary scripts such as `install-sh`, `config.guess`, and `config.sub`.
7. Lines 2790-3774 discover and sanity-check the C compiler, executable/object suffixes, cross-compiling status, GNU C support, default `CFLAGS`, ISO C89 mode, `-c -o` support, and the C preprocessor.
8. Lines 3777-4095 find `grep`/`egrep`, check standard headers, set feature-test macros such as `STDC_HEADERS`, `_GNU_SOURCE`, and `__EXTENSIONS__`, and handle Minix-specific defines.
9. Lines 4098-4238 canonicalize build/host/target triplets via `config.sub`, split them into CPU/vendor/OS fields, compute noncanonical aliases, and define raw libstdc++ include/link flags for sanitizer C++ runtime builds.
10. Lines 4242-5082 perform Automake setup: locate `install`, validate sane build environment and timestamps, configure `missing`, `install_sh`, `STRIP`, `MKDIR_P`, `AWK`, make include style, dependency tracking, silent rules, package identity, tar variables, C dependency mode, `rm -f` behavior, maintainer mode, and `toolexec*` installation directories.
11. Lines 5086-6200 repeat/extend compiler setup for later build phases: re-run C compiler probes, discover `CXX`, set `GXX`/`CXXFLAGS`, determine C++ dependency mode, default `CCAS`/`CCASFLAGS` from C compiler settings, and determine assembler dependency mode.
12. Lines 6203-9061 enter Libtool setup: find `ranlib`, initialize Libtool 2.2.7a variables, find robust `sed`/`fgrep`, discover linker/NM/DUMPBIN/OBJDUMP, compute command-line length limits, shell capabilities, reload commands, dependent-library recognition rules, clang/GCC LTO archive plugin options, `AR`/`STRIP`/`RANLIB`, old archive commands, global symbol extraction, libtool lock behavior, host-specific linker ABI flags, and the first Darwin tool probes. The chunk ends while handling cross-tool warning logic for `OTOOL`.

## State And Outputs

- Core state variables include `srcdir`, `prefix`, `exec_prefix`, `build_alias`, `host_alias`, `target_alias`, `build`, `host`, `target`, `build_cpu`, `host_cpu`, `target_cpu`, `build_os`, `host_os`, `target_os`, `cross_compiling`, `ac_tool_prefix`, `multi_basedir`, `version_specific_libs`, `toolexecdir`, and `toolexeclibdir`.
- Compiler state includes `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `CXX`, `CXXFLAGS`, `CXXCPP`, `GXX`, `CCAS`, `CCASFLAGS`, and dependency-mode variables `CCDEPMODE`, `CXXDEPMODE`, `CCASDEPMODE`.
- Automake state includes `INSTALL*`, `STRIP`, `MKDIR_P`, `AWK`, `SET_MAKE`, `DEPDIR`, `AMDEP_*`, `am__include`, `am__quote`, `AM_V`, `AM_DEFAULT_V`, `MAINTAINER_MODE_*`, and `MAINT`.
- Libtool state includes `RANLIB`, `SED`, `FGREP`, `LD`, `with_gnu_ld`, `NM`, `DUMPBIN`, `LN_S`, `max_cmd_len`, `reload_cmds`, `OBJDUMP`, `deplibs_check_method`, `file_magic_cmd`, `LLVM_CONFIG`, `AR`, `AR_FLAGS`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `LTCC`, `LTCFLAGS`, `lt_cv_sys_global_symbol_pipe`, `enable_libtool_lock`, `need_locks`, and Darwin variables `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`.
- Files produced or touched during configuration include `config.log`, `confdefs.h`, transient `conftest*` files/directories, `confinc`, `confmf`, and later `config.status` inputs through `ac_config_commands`.
- Preprocessor definitions written to `confdefs.h` in this chunk include package identity, `STDC_HEADERS`, `HAVE_*` header macros, Minix/POSIX feature macros when applicable, and generic extension macros.

## Dependencies

- Requires a Bourne-compatible shell and may re-exec through `CONFIG_SHELL`.
- Requires GCC tree auxiliary scripts: `install-sh` or alternatives, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh`.
- Requires source file `include/sanitizer/common_interface_defs.h` to validate `srcdir`.
- Uses C/C++/assembler toolchains and common Unix utilities: `hostname`, `uname`, `sed`, `grep`, `egrep`, `fgrep`, `diff`, `sort`, `uniq`, `make`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `file`, `objdump`, `nm`, `ld`, `ar`, `ranlib`, and platform-specific tools.
- Depends on GCC driver queries such as `-print-multi-os-directory`, `-print-prog-name`, and `-print-file-name`.
- For clang/LTO plugin support, optionally depends on `llvm-config`, `LLVMgold.so`, and GCC LTO plugin libraries.
- For Darwin hosts, optionally depends on `dsymutil`, `nmedit`, `lipo`, and `otool`.

## Risks And Edge Cases

- This is generated code; manual edits are fragile and should normally be made in the generating `configure.ac`/M4 inputs instead of this script.
- Shell portability dominates the early logic. Small changes to quoting, `IFS`, traps, or temporary-file cleanup can break old shells or cross environments.
- Cache reuse is strict for precious variables; changing `CC`, `CFLAGS`, `CPPFLAGS`, etc. between cached runs intentionally aborts.
- Cross-compilation behavior is sensitive: the script warns when unprefixed tools are used with a host triplet and may mark `cross_compiling=maybe` for multilib subdirectories.
- Compiler probes execute generated test programs when not cross-compiling. Incorrect `--host` usage or emulated environments can make the cross-compilation decision fail.
- The `toolexeclibdir` calculation depends on `version_specific_libs`, `with_cross_host`, `with_toolexeclibdir`, `target_alias`, `gcc_version`, `MULTISUBDIR`, and `$CC -print-multi-os-directory`; several of those are consumed or defined outside this chunk.
- Libtool tool discovery mutates `AR`, `RANLIB`, `LD`, and linker flags based on detected plugin and host ABI support. Misdetected plugin support can break static archives or LTO objects.
- Some platform cases rely on `/usr/bin/file`, `/sbin/sysctl`, `/usr/sbin/sysctl`, or OS-specific linker emulations, so nonstandard build hosts may fall back to conservative defaults or fail.
- The chunk ends mid-Darwin tool discovery branch, so the final values and conditionals for `OTOOL`, `OTOOL64`, and later Libtool shared-library behavior are unresolved here.

## Unresolved Cross-Chunk References

- Sanitizer feature conditionals declared in `ac_subst_vars` are not resolved in this chunk: `SANITIZER_SUPPORTED_*`, `ASAN/TSAN/LSAN/HWASAN_SUPPORTED_*`, `USING_MAC_INTERPOSE_*`, and `link_lib*`.
- Libbacktrace substitutions are declared but not configured here: `BACKTRACE_SUPPORTED`, `FORMAT_FILE`, `VIEW_FILE`, `ALLOC_FILE`, `BACKTRACE_USES_MALLOC`, `BACKTRACE_SUPPORTS_THREADS`, `RPC_DEFS`, and `LIBBACKTRACE_SUPPORTED_*`.
- Warning and sanitizer object variables such as `WARN_FLAGS`, `SANITIZER_COMMON_TARGET_DEPENDENT_OBJECTS`, `TSAN_TARGET_DEPENDENT_OBJECTS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, and `EXTRA_ASFLAGS` are listed for substitution but set later.
- `gcc_version`, `MULTISUBDIR`, `with_cross_host`, `enable_shared`, `enable_static`, `with_pic`, `enable_fast_install`, `enable_darwin_at_rpath`, `enable_werror`, `with_gcc_major_version_only`, and `enable_cet` are parsed or referenced here but require later logic to determine final behavior.
- `config.status` generation, Makefile output creation, final substitution validation, and cleanup are outside this chunk.


### chunk_fcc656ae99f2_0002 lines 9062-17382

# Chunk Research: chunk_fcc656ae99f2_0002

Source: `sources/gcc/libsanitizer/configure`
Line range: 9062-17382

## Scope

This chunk is the main generated Autoconf/libtool setup for `libsanitizer`, followed by the beginning of sanitizer- and libbacktrace-specific feature detection. It starts in the tail of Darwin tool discovery for `OTOOL64` and ends inside the `rpc/xdr.h` header probe; the probe result and later substitutions continue in the next chunk.

## APIs and Configure Surface

- User-facing configure switches handled here include `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--enable-darwin-at-rpath`, and later `--enable-werror` begins just after this chunk. These switches feed generated variables such as `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, and `enable_darwin_at_rpath`.
- Libtool command/configuration outputs established here include `LIBTOOL_DEPS`, `LIBTOOL`, `objdir`, `LT_OBJDIR`, C tag variables, C++ tag variables, dynamic linker metadata, hardcode mode, dlopen support, stripping commands, and `ac_config_commands` entries for `libtool` and `gstdint.h`.
- Generated config header definitions emitted in this chunk include `HAVE_DLFCN_H`, `LT_OBJDIR`, `SIZEOF_VOID_P`, `HAVE_CLOCK_GETRES`, `HAVE_CLOCK_GETTIME`, `HAVE_CLOCK_SETTIME`, `HAVE_LSTAT`, `HAVE_READLINK`, `HAVE_SYNC_FUNCTIONS`, `HAVE_ATOMIC_FUNCTIONS`, `BACKTRACE_ELF_SIZE`, `HAVE_SYS_MMAN_H`, `HAVE_ALLOCA_H`, `HAVE_LINK_H`, `HAVE_DL_ITERATE_PHDR`, `HAVE_FCNTL`, `HAVE_DECL_STRNLEN`, and `HAVE_GETEXECNAME`.
- Automake conditional variables set here include `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, `TSAN_SUPPORTED_TRUE/FALSE`, `LSAN_SUPPORTED_TRUE/FALSE`, `HWASAN_SUPPORTED_TRUE/FALSE`, `USING_MAC_INTERPOSE_TRUE/FALSE`, `SANITIZER_SUPPORTED_TRUE/FALSE`, and the inputs for `LIBBACKTRACE_SUPPORTED_TRUE/FALSE` are established near the end but the conditional assignment itself is outside this chunk.
- Library link variables are initialized and adjusted: `link_sanitizer_common`, `link_libasan`, `link_libhwasan`, `link_libtsan`, `link_libubsan`, and `link_liblsan`. The common set starts as `-lpthread -lm`; `-lrt` is added if `shm_open` in `librt` links, `-ldl` is added if `dlsym` in `libdl` links, and `-lrt` is also added specifically to ASan and TSan if `clock_gettime` needs `librt`.
- Backtrace configuration outputs selected here include `FORMAT_FILE`, `VIEW_FILE`, `ALLOC_FILE`, `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, and `BACKTRACE_SUPPORTS_THREADS`.

## Control Flow

- Lines 9062-9315 finish tool discovery and Darwin linker capability probes. `OTOOL64` is selected from a prefixed or unprefixed program, with a cross-tool warning if an unprefixed tool is used while cross-compiling. Darwin-specific probes test `-single_module`, `-exported_symbols_list`, and `-force_load`, then derive `_lt_dar_allow_undefined`, `_lt_dar_single_mod`, `_lt_dar_export_syms`, and `_lt_dsymutil`.
- Lines 9316-10379 set generic libtool options and the C tag compiler baseline. The script checks `dlfcn.h`, parses shared/static/PIC/fast-install options, chooses `.libs` versus `_libs`, initializes core libtool state, finds `file` when `deplibs_check_method` needs file magic, prepares C compile/link commands, captures compiler/linker warning boilerplate, computes GCC no-builtin behavior, and chooses a host-specific C PIC/static/linker-wrapper flag set.
- Lines 10143-10379 validate C compiler flags. The configured PIC and static flags are tested by compiling/linking small `conftest` programs. The script tests `-c -o`, warns about unsafe parallel builds if locking is needed and hard links are inadequate, and initializes shared-library link variables for the C tag.
- Lines 10380-11742 select C shared-library construction commands. A large `case $host_os` matrix distinguishes GNU ld and native linkers and fills variables such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_libdir_flag_spec`, `allow_undefined_flag`, `export_dynamic_flag_spec`, `whole_archive_flag_spec`, `link_all_deplibs`, `runpath_var`, and `ld_shlibs`. Important platform cases include AIX, Darwin, Cygwin/MinGW, Linux/GNU ELF, FreeBSD, HP-UX, IRIX, Solaris, OpenBSD, OSF, UnixWare/SCO, and VxWorks.
- Lines 11743-12536 derive dynamic linker and install/runtime metadata for the C tag. Another host matrix sets `version_type`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `hardcode_into_libs`, and `dynamic_linker`. Linux-like hosts also test whether `LD_LIBRARY_PATH` overrides `RUNPATH` and may read `/etc/ld.so.conf` for default search paths.
- Lines 12537-13078 compute C hardcoding policy, dlopen support, strip commands, and final shared/static decisions. `hardcode_action` becomes `relink`, `immediate`, or `unsupported`; fast install may be disabled or marked needless. If enabled, dlopen discovery checks `load_add_on`, `LoadLibrary`, `dlopen`, `shl_load`, and `dld_link`, then may compile and run self-dlopen tests when not cross-compiling. Stripping is set for GNU strip or Darwin strip. AIX-specific logic may force static/shared choices.
- Lines 13079-16288 configure the C++ libtool tag when a usable `CXX` exists. The script sanity-checks `CXXCPP`, initializes `_CXX` variables, temporarily swaps `CC`, `LD`, `GCC`, and linker-cache variables to probe the C++ compiler, repeats shared-library and dynamic-linker host matrices for C++, extracts pre/post dependency objects and libraries from verbose C++ link output, tests C++ PIC/static/`-c -o` behavior, computes `archive_cmds_need_lc_CXX`, and derives `hardcode_action_CXX`. It restores the C compiler environment before leaving the C++ tag.
- Lines 16289-16421 register libtool generation, locate an `awk` implementation, set Darwin-at-rpath conditionals, and compute `SIZEOF_VOID_P`.
- Lines 16395-16421 source `${srcdir}/configure.tgt`, which sets target support variables for ThreadSanitizer, LeakSanitizer, and HWAddressSanitizer. The resulting `TSAN_SUPPORTED`, `LSAN_SUPPORTED`, and `HWASAN_SUPPORTED` values drive conditional Makefile inclusion later.
- Lines 16422-16606 check common C functions and sanitizer link libraries. The script probes `clock_getres`, `clock_gettime`, `clock_settime`, `lstat`, and `readlink`; probes `shm_open` in `-lrt`, `dlsym` in `-ldl`, and `clock_gettime` in `-lrt`; handles Darwin interposition by setting `MAC_INTERPOSE=true` and disabling static libraries on Darwin hosts.
- Lines 16607-16760 test platform prerequisites and compiler atomic primitives. Linux targets must compile calls to `__NR_gettid`, `__NR_futex`, and `__NR_exit_group`; other targets are assumed supported. `__sync_*` and `__atomic_*` builtins are link-tested unless building as a GCC target library, where they are assumed present.
- Lines 16761-17287 configure embedded libbacktrace support and generated `gstdint.h`. The script compiles an object, uses `${AWK} -f $srcdir/../libbacktrace/filetype.awk` to classify it, selects `elf.lo` or `unknown.lo`, sets `BACKTRACE_ELF_SIZE`, searches for a usable `stdint.h`/`inttypes.h`/`sys/inttypes.h` or fallback integer typedef strategy, computes type sizes as needed, registers `gstdint.h`, and chooses `VIEW_FILE`/`ALLOC_FILE` from `mmap`, `read`, `mmapio`, `alloc`, and `mmap` support.
- Lines 17288-17382 start additional libbacktrace/platform probes. The chunk completes `link.h`/`dl_iterate_phdr`, `fcntl`, `strnlen` declaration, and `getexecname` checks, then starts the `rpc/xdr.h` header loop but stops before the loop's result handling.

## State and Data Dependencies

- This chunk relies on Autoconf helper functions and shell variables defined earlier, including `as_fn_executable_p`, `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_compute_int`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_decl`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_try_link`, `as_echo`, `as_tr_sh`, and `as_tr_cpp`.
- Tool variables assumed from earlier configure logic include `CC`, `CXX`, `CPP`, `CXXCPP`, `LD`, `LDCXX`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `OTOOL`, `OTOOL64`, `DSYMUTIL`, `STRIP`, `GREP`, `EGREP`, `SED`, `AWK`, `RM`, `ECHO`, `SHELL`, `PATH_SEPARATOR`, `ac_exeext`, `ac_objext`, and `ac_executable_extensions`.
- Host/target state is central: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `with_target_subdir`, `with_multisubdir`, `multilib`, `MACOSX_DEPLOYMENT_TARGET`, `GCC`, `GXX`, `cross_compiling`, and `with_gnu_ld` select most branches.
- Cache variables are heavily used and mutated. Key examples are `lt_cv_*` libtool probes, `ac_cv_*` Autoconf probes, `libsanitizer_cv_sys_sync`, `libsanitizer_cv_sys_atomic`, `libsanitizer_cv_as_sym_assign`, and `libsanitizer_cv_sys_filetype`.
- Several temporary source/object/executable files are created and removed under names such as `conftest.c`, `conftest.cpp`, `conftest.$ac_ext`, `conftest.$ac_objext`, `conftest$ac_exeext`, `libconftest.a`, `libconftest.dylib`, `conftest.err`, and `conftest.exp`.
- C++ tag probing temporarily overrides global compiler/linker variables and then restores them. During that window, `CC` points at `CXX`, `GCC` points at `GXX`, `LD` may point at the C++ linker, and C++ probe results are stored in `_CXX`-suffixed variables.
- The chunk sources `${srcdir}/configure.tgt` and uses `$srcdir/../libbacktrace/filetype.awk`, so correctness depends on those external source-tree files and on the generated configure script being run from a build directory with a valid `srcdir`.

## Risks and Fragile Points

- The code is generated configure/libtool shell with large platform matrices. Manual edits are high risk because ordering and shared global variables are intentional; comments explicitly warn that some libtool macros lack encapsulation and must not be reordered casually.
- Many probes depend on successful compile/link/run of generated test programs. Cross builds often cannot run tests, so the script substitutes assumptions such as `cross`, `yes` for target-library atomic support, or header-based detection. These assumptions can mis-detect unusual targets.
- C and C++ tag logic share global variables but also maintain suffixed variants. A missed restore of `CC`, `LD`, `GCC`, `with_gnu_ld`, or cached linker variables would corrupt later C configure checks.
- Darwin `@rpath` handling is duplicated in C and C++ sections. It is sensitive to `MACOSX_DEPLOYMENT_TARGET`, `host_os`, and the `enable_darwin_at_rpath` state already chosen by earlier branches.
- Linux dynamic linker detection reads `/etc/ld.so.conf` and included files through an `awk` command. Build-host contents can influence `sys_lib_dlsearch_path_spec`, which is expected for native builds but can be surprising in cross or containerized environments.
- The hardcode and fast-install decisions depend on subtle combinations of `hardcode_direct`, `hardcode_minus_L`, `inherit_rpath`, `shlibpath_overrides_runpath`, and `enable_shared`. Regressions here would show up as bad relinking behavior or installed binaries finding the wrong shared libraries.
- The sanitizer support check for Linux only compiles syscall references; it does not run them. Headers may expose syscall numbers even if the runtime kernel or target environment behaves differently.
- `filetype.awk` classification drives `FORMAT_FILE` and `BACKTRACE_ELF_SIZE`. If object format detection fails, backtrace support degrades to `unknown.lo` and `backtrace_supported=no`.
- The chunk ends inside a header probe for `rpc/xdr.h`; interpreting `rpc_defs` or final RPC-related defines requires the next chunk.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of this chunk: `OTOOL64` discovery starts mid-tool-selection flow and depends on `ac_tool_prefix`, `ac_tool_warned`, `cross_compiling`, and earlier Darwin tool variables.
- Earlier configure setup defines the Autoconf helpers, baseline compiler checks, package variables, libtool macro inputs, and many tool/cache variables used throughout this chunk.
- `${srcdir}/configure.tgt` is external to this file and determines `TSAN_SUPPORTED`, `LSAN_SUPPORTED`, and `HWASAN_SUPPORTED`; this chunk only consumes its results.
- `$srcdir/../libbacktrace/filetype.awk` supplies object-file classification used for `FORMAT_FILE` and `BACKTRACE_ELF_SIZE`.
- The next chunk completes the `rpc/xdr.h` probe that begins at line 17379, then handles `tirpc/rpc/xdr.h`, `RPC_DEFS`, `LIBBACKTRACE_SUPPORTED_TRUE/FALSE`, `ac_config_files`, warning flags, substitutions, and final config generation.


### chunk_a45f1e90cadd_0003 lines 17383-20812

# Chunk Research: chunk_a45f1e90cadd_0003

Source path: `sources/gcc/libsanitizer/configure`
Line range: 17383-20812

## Scope

This chunk is the final slice of the generated GNU Autoconf 2.69 `configure` script for GCC's `libsanitizer` subtree. It starts in the tail of RPC/XDR header probing, finishes the libsanitizer-specific configuration decisions, then emits and optionally runs `config.status`. The range ends at physical EOF, so all remaining output generation for `Makefile`, `config.h`, `libtool`, `gstdint.h`, sanitizer subdirectory makefiles, and final warnings is visible here.

Because this is generated shell, most "APIs" are script entry points, command-line options, generated files, cache variables, and `config.status` tags rather than C functions.

## APIs And Outputs

- Public configure options handled in this range:
  - `--enable-werror` controls whether `-Werror` is appended to `WARN_FLAGS` unless explicitly set to `no`.
  - `--with-gcc-major-version-only=yes` switches `get_gcc_base_ver` from `cat` to a `sed` command that extracts only the leading major version.
  - `--enable-cet=yes|no|auto` controls Intel CET probing and flag injection.
- Header/config defines completed in this chunk:
  - `HAVE_RPC_XDR_H` and `HAVE_TIRPC_RPC_XDR_H` are added to `confdefs.h` when the corresponding headers were detected.
  - `RPC_DEFS` is derived as preprocessor flags with explicit `=1` or `=0` values for both RPC header probes.
- Automake/libsanitizer conditionals finalized or checked:
  - `LIBBACKTRACE_SUPPORTED_TRUE/FALSE` is set only when `BACKTRACE_SUPPORTED=1` and `BACKTRACE_USES_MALLOC=0`.
  - Required conditionals are validated before `config.status` creation: `AMDEP`, `am__fastdepCC`, `MAINTAINER_MODE`, `am__fastdepCXX`, `am__fastdepCCAS`, `ENABLE_DARWIN_AT_RPATH`, `TSAN_SUPPORTED`, `LSAN_SUPPORTED`, `HWASAN_SUPPORTED`, `USING_MAC_INTERPOSE`, `SANITIZER_SUPPORTED`, and `LIBBACKTRACE_SUPPORTED`.
- Configured files registered:
  - Always: `Makefile`, `libsanitizer.spec`, `libbacktrace/backtrace-supported.h`, `config.h`, `interception/Makefile`, `sanitizer_common/Makefile`, `libbacktrace/Makefile`, `lsan/Makefile`, `asan/Makefile`, and `ubsan/Makefile`.
  - Conditional: `tsan/Makefile` when `TSAN_SUPPORTED=yes`, and `hwasan/Makefile` when `HWASAN_SUPPORTED=yes`.
- `config.status` supports the tags `default-1`, `depfiles`, `libtool`, `gstdint.h`, all registered files above, and `config.h`.
- Generated side outputs at runtime include `confcache`, `config.status`, `config.log` appends, generated makefiles, `config.h`, `libtool`, `gstdint.h`, dependency stub files under Automake `$(DEPDIR)`, `stamp-hN`, and temporary files/directories such as `confXXXXXX`, `tmp-stdint.h`, `vpsed$$`, and `tmp$$`.

## Control Flow

- The chunk begins by finishing header checks. It appends `rpc_defs` based on cached `ac_cv_header_rpc_xdr_h` and a new `ac_cv_header_tirpc_rpc_xdr_h` probe, then assigns `RPC_DEFS`.
- It registers output files and parses late options, then probes warning options by temporarily replacing `CFLAGS` with each tested warning flag and compiling an empty C program through `ac_fn_c_try_compile`. Supported flags are accumulated in `WARN_FLAGS`; `CFLAGS` is restored afterward.
- CET flow is host-sensitive:
  - On Linux x86 and x86_64 with `--enable-cet=auto`, the script compiles with `-fcf-protection`, rejects targets without `__SSE2__`, and requires assembler acceptance of `asm ("setssbsy")`.
  - With `--enable-cet=yes`, assembler support for `setssbsy` is mandatory and failure aborts configure.
  - Other hosts force `enable_cet=no`.
  - Successful CET detection sets `CET_FLAGS="-fcf-protection -mshstk"`.
- For MIPS hosts, `FILE64_FLAGS="-D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64"` is added to keep sanitizer `stat` layout synchronized with LLVM. Non-MIPS hosts get no file-offset flags here.
- The script updates the configure cache, normalizes `prefix` and `exec_prefix`, converts `LIBOBJS` into `LIBOBJS`/`LTLIBOBJS` object lists, and validates Automake conditionals.
- `config.status` is emitted as an executable shell script. It contains its own M4sh prologue, option parser, `--recheck` path, substitution machinery, config header machinery, and tag dispatch.
- If `no_create` is not `yes`, configure temporarily redirects fd 5 away from `config.log`, executes `$SHELL $CONFIG_STATUS` with `--quiet` when requested, restores logging, and exits nonzero if `config.status` failed.
- At the very end, unrecognized configure options are warned about when option checking is enabled.

## State And Data Effects

- The chunk mutates build configuration state through shell variables: `rpc_defs`, `RPC_DEFS`, `LIBBACKTRACE_SUPPORTED_TRUE/FALSE`, `ac_config_files`, `ac_config_headers`, `WARN_FLAGS`, `get_gcc_base_ver`, `enable_cet`, `CET_FLAGS`, `FILE64_FLAGS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, `EXTRA_ASFLAGS`, `LIBOBJS`, and `LTLIBOBJS`.
- It writes feature definitions into `confdefs.h`, then embeds those definitions into `config.status` so `config.h` can be generated from `config.h.in`.
- It writes cache state only if the selected `cache_file` is writable and differs from the new `confcache`; `/dev/null` is deliberately not updated.
- `config.status` creates a private temporary directory and installs cleanup traps unless `--debug` was requested.
- `CONFIG_FILES` generation substitutes `@...@` variables through generated AWK scripts, applies `VPATH` neutralization when `srcdir=.`, handles old templates that reference dataroot-derived variables, and atomically replaces generated files via temporary output.
- `CONFIG_HEADERS` generation uses an AWK script derived from `confdefs.h`, preserves existing `config.h` if unchanged, and writes Automake stamp files.
- The `depfiles` command scans generated Makefiles for Automake dependency includes and creates missing dependency files containing `# dummy`.
- The `libtool` command writes the configured libtool script, imports pieces from `$ac_aux_dir/ltmain.sh`, selects optimized shell helper implementations when available, appends C and CXX tag configurations, and marks the result executable.
- The `gstdint.h` command writes a generated fallback integer-types header from cached type/header probes and replaces the existing file only when contents differ.
- Sanitizer subdirectory Makefile post-processing removes a VPATH helper expression, appends `MULTISUBDIR =`, then sources `${multi_basedir}/config-ml.in` with `ml_norecursion=yes`.

## Dependencies

- Autoconf/M4sh helpers and variables defined earlier are required: `as_fn_error`, `as_fn_append`, `as_fn_mkdir_p`, `as_fn_exit`, `ac_fn_c_try_compile`, `ac_fn_c_check_header_mongrel`, `as_echo`, `as_tr_sh`, `as_dirname`, `as_expr`, `ac_includes_default`, and many logging/status variables.
- Compiler and toolchain dependencies include `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, assembler support for CET instructions, `$CC --version` for `gstdint.h`, and basic POSIX tools such as `sed`, `awk`, `grep`, `sort`, `diff`, `mv`, `cmp`, `chmod`, `mktemp`, `mkdir`, and `expr`.
- Build-system inputs include Makefile/config templates, `config.h.in`, `${multi_basedir}/config-ml.in`, `$ac_aux_dir/ltmain.sh`, Automake-generated Makefile content, and prior libtool probe results.
- Cached probe variables from earlier chunks drive generated output: `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, `TSAN_SUPPORTED`, `HWASAN_SUPPORTED`, `acx_cv_header_stdint`, `acx_cv_type_int*_t`, `ac_cv_type_*`, `ac_cv_sizeof_void_p`, libtool `lt_*` variables, and all substitution names in `ac_subst_vars`.
- Host/build identity variables from earlier canonicalization drive CET, file-offset, libtool, and path behavior: `host`, `host_os`, `build`, `target`, `srcdir`, `ac_pwd`, `with_multisubdir`, `with_multisrctop`, `with_target_subdir`, and `multi_basedir`.

## Risks And Invariants

- This range is generated code; manual edits are fragile because quoting layers alternate between configure-time shell, generated `config.status` shell, generated AWK, generated sed scripts, and generated libtool shell.
- `--enable-cet=yes` is intentionally hard-failing on x86 Linux if the assembler cannot compile `setssbsy`. `auto` silently disables CET on failure, so behavior differs sharply by option value.
- CET auto-detection requires `__SSE2__` in the compile test. On unusual x86 configurations this can disable CET even if parts of the assembler/toolchain know the instruction.
- `EXTRA_ASFLAGS=$CET_FLAGS` overwrites rather than appends to any prior `EXTRA_ASFLAGS` value visible at this point. This appears deliberate in the generated script but is an integration risk if earlier chunks expect preexisting assembler flags to survive.
- `FILE64_FLAGS` is MIPS-only in this chunk despite the comment saying the flags are always set to sync with LLVM; cross-chunk or source macro history is needed to explain that discrepancy.
- `WARN_FLAGS` support checks compile with only the candidate option in `CFLAGS`, not the user's full saved `CFLAGS`. That isolates warning-flag acceptance but may miss interactions with user-required compiler modes.
- `RPC_DEFS` always records both header tests as explicit 0/1 flags; downstream code must tolerate systems where neither RPC header is present.
- `gstdint.h` generation depends on earlier type probes being internally consistent. For example, missing or malformed `acx_cv_type_intptr_t` would produce invalid `typedef u$acx_cv_type_intptr_t uintptr_t;`.
- The Makefile post-processing cases use unquoted `$ac_file`, `vpsed$$`, and `tmp$$`; paths with shell metacharacters or whitespace would be unsafe. Autoconf generally assumes sane generated file names here.
- Sourcing `${multi_basedir}/config-ml.in` is a control-flow dependency with side effects on generated Makefiles. Missing or incompatible multilib support scripts abort or corrupt per-directory generation.
- `config.status` executes generated commands from prior probe variables, especially libtool command fragments. Correct quoting of `sed_quote_subst`, `double_quote_subst`, and delayed substitutions is critical.
- Running with `--debug` disables normal temporary directory cleanup, leaving generated intermediates in the build directory.

## Unresolved Cross-Chunk References

- The first `rpc/xdr.h` probe begins before line 17383; this chunk only shows its successful define emission and `rpc_defs` mapping.
- The origin and intended consumers of `RPC_DEFS`, `WARN_FLAGS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, `EXTRA_ASFLAGS`, and `get_gcc_base_ver` are outside this line range in templates or Makefile fragments.
- The definitions and prior assignments for all validated Automake conditionals are earlier in `configure`; this chunk only checks that they exist.
- The full libtool probe logic that produces the numerous `lt_*`, `archive_*`, `hardcode_*`, and CXX tag variables is before this chunk.
- The `gstdint.h` decision tree depends on integer type probes around the earlier `checking what to include in gstdint.h` section and on consumers of the generated header elsewhere.
- The semantics of `${multi_basedir}/config-ml.in` are external to this file; this chunk only shows where it is sourced.
- The templates for `Makefile`, `libsanitizer.spec`, `libbacktrace/backtrace-supported.h`, subdirectory Makefiles, and `config.h.in` are not visible here, so the exact substitutions consumed from this chunk must be verified against those files.
- Tests that validate generated configure output, CET flag behavior, RPC header macro propagation, multilib makefile rewriting, and sanitizer subdirectory selection are outside this chunk.

