# Research: sources/gcc/libphobos/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b3bab70c2b4b_0001: lines 1-9203
- chunk_2f3f51b5ffb2_0002: lines 9204-17275
- chunk_29f5a952c71f_0003: lines 17276-18978

## Synthesized Findings

### chunk_b3bab70c2b4b_0001 lines 1-9203

# Chunk Research: chunk_b3bab70c2b4b_0001

Source path: `sources/gcc/libphobos/configure`
Line range: 1-9203

## Scope Summary

This chunk is the generated Autoconf/Automake/Libtool front half of `libphobos/configure`. It initializes portable shell behavior, parses user-facing configure options, validates source/build directories and cache state, discovers C and D compilers, checks common C headers and build tools, handles selected libphobos-specific setup such as GDC compilation and CET flags, then enters the default C libtool configuration. The chunk ends mid-libtool compiler capability probing at line 9203, before the full libtool script and later libphobos/druntime platform feature checks are complete.

## Exposed Configure API

The command-line API visible in this chunk includes standard Autoconf installation and system-type options plus libphobos-specific toggles:

- `--enable-multilib`, defaulting to `yes`, controls multi-variant runtime builds.
- `--enable-cet={yes,no,auto}`, defaulting to `auto`, probes Intel CET support for x86 Linux targets.
- `--enable-shared[=PKGS]`, `--enable-static[=PKGS]`, `--with-pic`, `--enable-fast-install`, and `--disable-libtool-lock` feed libtool state.
- `--enable-maintainer-mode`, `--enable-silent-rules`, and `--enable-werror` are advertised; only maintainer and silent rules are acted on in this chunk.
- `--enable-libphobos`, `--with-libphobos-druntime-only={yes,no,auto}`, and `--enable-libphobos-checking[=LIST]` are advertised and registered, but their decisive logic appears after this chunk.
- `--without-libatomic`, `--without-libbacktrace`, `--with-target-system-zlib={yes,no,auto}`, `--with-cross-host=HOST`, `--with-gcc-major-version-only`, `--enable-version-specific-runtime-libs`, and `--with-toolexeclibdir=DIR` are accepted but mostly unresolved in this chunk.

Influential environment variables declared here include `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `GDC`, `GDCFLAGS`, `CCAS`, and `CCASFLAGS`. The script records these as precious variables where applicable and rejects cache reuse if their values change incompatibly.

The generated helper API in this chunk includes:

- Shell helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- C test helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_func`, and `ac_fn_c_check_member`.
- D test helpers: `ac_fn_d_try_compile` and `ac_fn_d_try_link`.

## Control Flow

Lines 1-564 perform M4sh initialization. The script normalizes shell behavior, probes usable echo/printf behavior, sets locale to `C`, disables problematic environment variables, locates its own path, and may re-exec under a better shell through `CONFIG_SHELL`. It then defines portable helper functions and fallback implementations for directory creation, executable checks, appending, arithmetic, and error exits.

Lines 570-1399 establish package identity and parse arguments. `PACKAGE_TARNAME` is `libphobos`, while `PACKAGE_NAME` and `PACKAGE_VERSION` are placeholders. The source tree is identified by `libdruntime/gcc/attribute.d`. Option parsing maps `--enable-*` and `--with-*` names to shell variables, warns or errors for unrecognized options depending on `--enable-option-checking`, validates absolute installation directories, infers preliminary cross-compilation state from `--build`/`--host`, resolves `srcdir`, and captures precious variable values for cache consistency.

Lines 1400-1621 print `--help`/`--version` output and optionally recurse into subdirectory help. This is where the user-visible libphobos options and `GDC`/`GDCFLAGS` environment variables are documented.

Lines 1623-2455 define compiler-test helpers, create `config.log`, install cleanup traps, initialize `confdefs.h`, load `config.site` files and caches, and reject cache reuse if precious environment variables changed. This section is generic Autoconf control scaffolding.

Lines 2456-2649 start the main body. The script selects `config.h` as a generated header, parses `--enable-multilib`, computes `multi_basedir`, marks multilib builds with subdirectories as possibly cross-compiling, finds auxiliary scripts (`install-sh`, `config.guess`, `config.sub`), canonicalizes build/host/target triplets, and applies a target-derived program prefix if appropriate.

Lines 2654-3965 perform C compiler, preprocessor, and base header setup. The script searches for prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, verifies that the C compiler links executables, computes `EXEEXT` and `OBJEXT`, detects GNU C, selects default `CFLAGS`, probes ISO C89 flags, checks `-c -o` support, discovers `CPP`, finds robust `grep` and `egrep`, checks ANSI and common headers, and defines portability macros such as `STDC_HEADERS`, `HAVE_*`, `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, and `__EXTENSIONS__`.

Lines 3965-4545 run Automake initialization. The script fixes `target_alias`, sets Automake API version `1.15`, discovers install tooling, validates build-environment sanity including timestamp behavior, constructs `program_transform_name`, locates the `missing` helper, sets `install_sh`, finds `strip` for cross builds, locates a thread-safe `mkdir -p`, finds `awk`, checks `MAKE`, configures silent-rule variables, rejects already-configured source directories, and sets `CYGPATH_W`.

Lines 4455-5430 include a repeated C compiler setup followed by D compiler setup. `CCAS` defaults to `CC` and `CCASFLAGS` to `CFLAGS`. The C compiler discovery/check sequence is repeated in generated form. Then the script switches to `ac_ext=d`, searches for prefixed and unprefixed `gdc`, records `GDC --version`, computes an absolute libphobos source directory, temporarily adds `-fno-druntime -nostdinc -I $phobos_cv_abs_srcdir/libdruntime` to `GDCFLAGS`, and compiles a minimal D source `module object; extern(C) int main() { return 0; }`. Failure to compile D sources is fatal.

Lines 5434-5684 handle maintainer mode, `ranlib`, `MAKE`, and CET. `--enable-maintainer-mode` sets `MAINTAINER_MODE_TRUE/FALSE` and `MAINT`. `RANLIB` is discovered. `--enable-cet` accepts only `yes`, `no`, or `auto`. For `i[34567]86-*-linux*` and `x86_64-*-linux*`, auto mode compiles with `-fcf-protection` and checks `__SSE2__` plus `asm ("setssbsy")`; explicit `yes` requires assembler support. Successful CET sets `CET_FLAGS="-fcf-protection -mshstk"` and `DCFG_ENABLE_CET=true`; otherwise `DCFG_ENABLE_CET=false`. `AR` defaults to `ar` if unset and `CC_FOR_BUILD` defaults to `gcc`.

Lines 5688-9203 begin Libtool 2.2.7a setup. The script warns on whitespace in `pwd`, defines libtool quoting substitutions, finds robust `sed`, `fgrep`, `ld`, `nm` or `dumpbin`, symlink support, maximum command-line length, shell features, `objdump`, platform-specific dependent-library recognition, clang/LLVM gold plugin support, `ar`/`strip`/`ranlib` with optional LTO plugin flags, old archive commands, symbol extraction pipelines from `nm`, libtool lock policy, platform linker/ABI fixes, Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`) and Darwin linker flags, `dlfcn.h`, shared/static/PIC/fast-install options, libtool output path, object directory, and initial C tag variables. The chunk ends while checking whether the C compiler supports `-fno-rtti -fno-exceptions`.

## State and Outputs

Major state initialized or mutated in this chunk:

- Package identity: `PACKAGE='libphobos'`, `VERSION='version-unused'`, `ac_unique_file='libdruntime/gcc/attribute.d'`.
- Build triples: `build`, `host`, `target` plus CPU/vendor/OS components; `cross_compiling` can be `no`, `yes`, or `maybe`.
- Installation and Automake state: `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, `INSTALL_DATA`, `MKDIR_P`, `AWK`, `SET_MAKE`, `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `CYGPATH_W`, `MAINTAINER_MODE_TRUE/FALSE`.
- C toolchain state: `CC`, `CFLAGS`, `CPP`, `GCC`, `EXEEXT`, `OBJEXT`, `CPPFLAGS`, `ac_cv_*` cache variables, and `confdefs.h` macros.
- D toolchain state: `GDC`, `GDCFLAGS`, D compile/link command templates, and `phobos_cv_abs_srcdir`.
- CET state: `enable_cet`, `CET_FLAGS`, and `DCFG_ENABLE_CET`.
- Libtool state: `LIBTOOL`, `LIBTOOL_DEPS`, `LD`, `NM`, `DUMPBIN`, `LN_S`, `max_cmd_len`, `OBJDUMP`, `deplibs_check_method`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, `old_archive_cmds`, `lock_old_archive_extraction`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `objdir`, and many `lt_cv_*` cache values.

Files created or modified at configure runtime include `config.log`, `confdefs.h`, temporary `conftest*` files, possible `.libs`/`_libs` probes, and later generated outputs through `config.status`. This chunk registers `config.h` via `ac_config_headers` and `default-1` via `ac_config_commands`, but actual output generation occurs after this chunk.

## Dependencies

Runtime dependencies visible here include a POSIX-ish shell, `sed`, `expr`, `grep`, `egrep`, `fgrep`, `sort`, `uniq`, `diff`, `mkdir`, `rm`, `ls`, `install` or `install-sh`, `config.guess`, `config.sub`, a working C compiler/preprocessor/linker, a working GDC compiler, `make`, `awk`, and archiving/binutils tools such as `ar`, `ranlib`, `strip`, `nm`, `ld`, and `objdump`. Darwin-specific paths require `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64` where applicable. Clang/LTO support may use `llvm-config`, `LLVMgold.so`, or GCC LTO plugin files.

Source-tree dependencies include `libdruntime/gcc/attribute.d` for source validation and `$phobos_cv_abs_srcdir/libdruntime` for the D compiler probe include path. The script also depends on `$ac_aux_dir/ltmain.sh` for libtool generation.

## Risks and Edge Cases

- The file is generated, so direct edits to this shell script risk being overwritten by Autoconf/Automake/Libtool regeneration.
- The source path and working directory checks reject spaces or shell metacharacters in several places. Libtool explicitly warns that whitespace in `pwd` is poorly supported.
- Cache reuse is intentionally brittle for precious variables; changing `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CPP`, or triplet aliases can force a fatal “environment can compromise the build” error.
- Cross-compilation uses prefixed tools when possible but falls back to unprefixed tools with warnings; a misconfigured `PATH` can silently select host tools until later failures.
- The D compiler probe is fatal and requires `GDC` to compile with `-fno-druntime -nostdinc -I <src>/libdruntime`. This can fail even if `gdc` exists but is not the matching in-tree compiler.
- A visible generated fallback assignment for prefixed GDC search uses `"$ac_tool_prefix}gdc"` with an unmatched brace. Earlier prefixed GDC discovery normally runs first, but if that later fallback is reached it could form an invalid command name.
- CET auto-detection is limited to x86 Linux host patterns and requires SSE2/multi-byte NOP support plus `setssbsy` assembler support. Explicit `--enable-cet=yes` is fatal if the assembler lacks CET support.
- The libtool dependent-library recognition table is platform-specific and can degrade to `unknown`; file-magic warnings indicate libtool may misclassify shared libraries.
- This chunk ends while libtool’s C compiler capability detection is incomplete, so variables such as PIC flags, shared-library link commands, and final libtool tag details are not fully determined here.

## Unresolved Cross-Chunk References

- `ac_subst_vars` lists many libphobos/druntime outputs not assigned in this chunk, including CPU/OS conditionals, `OS_DFLAGS`, `OS_LINK_SPEC`, `DCFG_THREAD_MODEL`, qsort/atomic/libatomic/libbacktrace/zlib support, libphobos enablement flags, checking flags, install directories, and warning flags. Their logic must appear later.
- `ac_subst_files` contains `DRTSTUFF_SPEC`, but this chunk does not determine its final substitution.
- `--enable-libphobos`, `--with-libphobos-druntime-only`, `--enable-libphobos-checking`, `--with-libatomic`, `--with-libbacktrace`, `--with-target-system-zlib`, `--with-toolexeclibdir`, and version-specific runtime options are accepted and advertised here but not resolved in this line range.
- `ac_config_commands="$ac_config_commands default-1"` is registered, but the corresponding command body and final `config.status` generation are outside this chunk.
- Libtool setup continues past line 9203. The final `libtool` script content, C tag variables, D tag variables, shared-library commands, PIC flags, and platform-specific link rules are cross-chunk dependencies.
- The generated output templates (`Makefile`, `libdruntime/Makefile`, `src/Makefile`, `testsuite/Makefile`, and `config.h` finalization, inferred from libphobos configure conventions) are not emitted in this chunk and require later lines for authoritative mapping.


### chunk_2f3f51b5ffb2_0002 lines 9204-17275

# Chunk Research: chunk_2f3f51b5ffb2_0002

Source path: `sources/gcc/libphobos/configure`  
Line range: 9204-17275

## Scope and Role

This chunk is generated Autoconf/Libtool shell code for `libphobos`. It starts inside the C Libtool compiler probe sequence, completes C shared-library/dynamic-linker setup, repeats much of the Libtool tag setup for the D compiler (`GDC`) with `_D`-suffixed variables, then runs libphobos/libdruntime-specific target, dependency, and feature detection. The chunk ends while writing the generated `config.status` script and serializing Libtool variables into it.

The code is not an application API surface in the usual sense. Its "APIs" are configure-time shell variables, cache variables, command-line options, generated config files, and Autoconf helper functions used by later Makefile generation and Libtool.

## Configure-Time Inputs and APIs

- Command-line options handled or consumed in this chunk include `--enable-werror`, `--with-gcc-major-version-only`, `--with-libatomic`, `--with-libbacktrace`, `--with-target-system-zlib`, `--with-cross-host`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--enable-libphobos`, `--with-libphobos-druntime-only`, and `--enable-libphobos-checking`.
- Compiler/linker command APIs are exercised through Autoconf helpers such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_try_cpp`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_member`, and `ac_fn_d_try_compile`/`ac_fn_d_try_link`.
- The chunk appends generated outputs to `ac_config_files`: `Makefile`, `libdruntime/gcc/config.d`, `libdruntime/gcc/libbacktrace.d`, `src/libgphobos.spec`, `testsuite/testsuite_flags`, `libdruntime/Makefile`, `src/Makefile`, and `testsuite/Makefile`.
- It appends the `libtool` config command to `ac_config_commands`, then later writes `CONFIG_STATUS` with option parsing for `--recheck`, `--file`, `--header`, `--config`, `--version`, `--debug`, and silent mode.
- It sources `${srcdir}/configure.tgt`, so host support decisions for `LIBPHOBOS_SUPPORTED` and `LIBDRUNTIME_ONLY` are delegated outside this chunk.

## Libtool C Probe Flow

- The chunk begins by finishing the C compiler `-fno-rtti -fno-exceptions` probe and conditionally appending those flags to `lt_prog_compiler_no_builtin_flag`.
- It computes C compiler PIC/linker/static flags in `lt_prog_compiler_pic`, `lt_prog_compiler_wl`, and `lt_prog_compiler_static` using `GCC`, `host_os`, `host_cpu`, `cc_basename`, and platform-specific cases. Unsupported or unusual targets can clear `enable_shared` or `lt_prog_compiler_can_build_shared`.
- It validates the PIC flag by compiling a test object and checking warnings against the captured compiler boilerplate. Failure clears `lt_prog_compiler_pic` and disables shared-library build capability for that compiler.
- It validates static-link flags through a link test, validates `-c -o` support, and uses hard-link checks to determine whether `need_locks` can be disabled when the compiler lacks direct `-c -o` support.
- It constructs shared-library linker behavior: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `allow_undefined_flag`, `no_undefined_flag`, export-symbol commands, hardcode/rpath behavior, `whole_archive_flag_spec`, `link_all_deplibs`, and `archive_cmds_need_lc`. This logic is mostly a large `host_os`/GNU-ld case table.
- It determines whether `-lc` must be explicitly linked by compiling a test object, evaluating `archive_cmds`, and grepping verbose linker output for ` -lc `.

## Dynamic Linker and Runtime Loading Flow

- The dynamic-linker block derives system library search paths from `$CC -print-search-dirs`, `-print-multi-os-directory`, `/etc/ld.so.conf`, and platform defaults.
- It sets platform metadata such as `version_type`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `shlibpath_overrides_runpath`, `hardcode_into_libs`, `need_lib_prefix`, `need_version`, `finish_cmds`, and dynamic linker names.
- Linux-like targets probe whether `LD_LIBRARY_PATH` overrides runpath by linking a test executable with an rpath and inspecting it with `OBJDUMP -p`.
- `hardcode_action` is derived as `relink`, `immediate`, or `unsupported` from hardcode/runpath capability. It can force `enable_fast_install=no` or `enable_fast_install=needless`.
- If `enable_dlopen` is enabled, the chunk locates a runtime loader API (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) and needed libraries (`-ldl`, `-ldld`, `-lsvld`). For `dlopen`, it can compile and run programs to test whether executables can `dlopen(0)` themselves, and whether statically linked executables can do the same. Cross builds record `cross` and later map that to unknown.
- Library stripping is configured through GNU `strip` detection or Darwin-specific `strip -x`/`strip -S`.
- Shared/static build decisions are finalized by combining `can_build_shared`, `enable_shared`, `enable_static`, and AIX namespace constraints.

## D Libtool Tag Flow

- The chunk switches to D test sources, saves `GDCFLAGS`, sets `GDCFLAGS` with `-fno-druntime -nostdinc -I $phobos_cv_abs_srcdir/libdruntime`, and defines simple D compile/link snippets.
- It temporarily maps Libtool's compiler variables to `GDC`: `CC=${GDC-"gdc"}`, `CFLAGS=$GDCFLAGS`, `GCC=yes`, `compiler_D=$CC`, and `LD_D=$CC`. Original C compiler state is saved in `lt_save_CC`, `lt_save_CFLAGS`, and `lt_save_GCC`.
- The D tag repeats PIC/static/`-c -o`/locking/linker-shared-library detection with `_D` variables: `lt_prog_compiler_pic_D`, `lt_prog_compiler_wl_D`, `lt_prog_compiler_static_D`, `archive_cmds_D`, `archive_expsym_cmds_D`, `hardcode_*_D`, `archive_cmds_need_lc_D`, and `hardcode_action_D`.
- Unlike the C dynamic-linker section, this D tag reuses shared dynamic-linker state such as `shlibpath_overrides_runpath` rather than recomputing a full separate dynamic-linker table in this chunk.
- After D Libtool setup, C compiler variables and `GDCFLAGS` are restored.
- Phobos then overrides Libtool's D PIC semantics: when shared libraries are enabled, `phobos_lt_pic_flag=-prefer-pic`, `phobos_compiler_pic_flag=$lt_prog_compiler_pic_D`, and `phobos_compiler_shared_flag=-fversion=Shared`; then `lt_prog_compiler_pic_D` is rewritten to include both PIC and D shared-runtime conditional compilation flags, and `pic_mode` is reset to `default`.

## Libphobos and Libdruntime Feature Flow

- The code canonicalizes `libphobos_builddir` and `libphobos_srcdir`, prepares `multilib_arg`, handles `--enable-werror`, and sets `WERROR_FLAG=-Werror` when requested.
- It probes whether `GDC` accepts `-ffunction-sections -fdata-sections` under `-g -Werror`, setting `SECTION_FLAGS` on success.
- Target CPU is normalized into automake conditionals for `aarch64`, `arm`, `loongarch`, `mips`, `powerpc`, `x86`, `s390x`/`DRUNTIME_CPU_SYSTEMZ`, and `s390`.
- Target OS is parsed from `target_os` into `druntime_cv_target_os`, then mapped to automake conditionals for AIX, Android, Darwin, DragonFlyBSD, FreeBSD, NetBSD, OpenBSD, Linux, MinGW, Solaris, and a broader POSIX conditional.
- `$GDC -v` is parsed for `Thread model:` and mapped to `DCFG_THREAD_MODEL` values `Posix`, `Single`, or `Win32`; unknown models are fatal.
- C probes set runtime configuration booleans for ARM EABI unwinder, minfo section bracketing (`DCFG_MINFO_BRACKETING`), `struct dl_phdr_info.dlpi_tls_modid`, Solaris/x86 TLS transition linker workarounds (`OS_LINK_SPEC`), Linux `getrandom` syscall availability (`OS_DFLAGS=-fversion=linux_legacy_emulate_getrandom` on absence), and `qsort_r`.
- D link probes search for libraries providing `malloc`, `pthread_create`, `cosf`, and `clock_gettime`, adding `-lc`, `-lpthread`, `-lm`, or `-lrt` to `LIBS` when required.
- D atomic builtin probes test byte, short, int, and long `gcc.builtins.__atomic_*` operations. Byte/short/int success enables `DCFG_HAVE_ATOMIC_BUILTINS`; long success enables `DCFG_HAVE_64BIT_ATOMICS`.
- `libatomic` integration is controlled by `enable_libatomic` and `with_libatomic`; when enabled it sets `DCFG_HAVE_LIBATOMIC=true` and `LIBATOMIC=../../libatomic/libatomic_convenience.la`, otherwise it reports disabled.
- `libbacktrace` integration is controlled by `enable_libbacktrace` and `with_libbacktrace`; when enabled it sets `LIBBACKTRACE=../../libbacktrace/libbacktrace.la`, temporarily adds `-I../libbacktrace`, checks `backtrace-supported.h`, and preprocesses `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, and `BACKTRACE_SUPPORTS_THREADS`.
- Network and context dependencies are added to `LIBS`: it reuses `lt_cv_dlopen_libs` when Libtool found dlopen libraries, tries `connect` in libc then `-lsocket`, handles a combined `-lsocket -lnsl` fallback for `accept`, and tries `gethostbyname` in `-lnsl`.
- Fiber context switching avoids `swapcontext` on CPUs with external asm support (`aarch64`, `arm`, x86, `powerpc`). Other targets must find `swapcontext` in libc or `-lucontext`, or configure exits.
- zlib handling validates `--with-target-system-zlib=yes|no|auto`, probes compile and run of `gzopen` with `-lz`, and either adds `-lz`, errors if required but unavailable, or uses `../../zlib/libz_convenience.la`.
- GCC D version paths come from `$srcdir/../gcc/BASE-VER`, optionally reduced to the major version by `--with-gcc-major-version-only`.
- Installation directory logic derives `libphobos_toolexecdir`, `libphobos_toolexeclibdir`, and `gdc_include_dir` from version-specific runtime settings, cross-host settings, `--with-toolexeclibdir`, `host_alias`, `target_alias`, `gcc_version`, and `$GDC -print-multi-os-directory`.
- Libphobos support is decided by sourced target metadata plus a Solaris/x86 linker TLS workaround guard, then `use_libphobos` and `only_libdruntime` set automake conditionals `ENABLE_LIBPHOBOS_*` and `ENABLE_LIBDRUNTIME_ONLY_*`.
- Libphobos checking flags parse comma-separated `--enable-libphobos-checking` values into `CHECKING_DFLAGS`, including release/assert/valgrind-related D flags.
- If minfo bracketing is unavailable, `DRTSTUFF_SPEC` points to `$srcdir/src/drtstuff.spec`; otherwise it uses `/dev/null`. `SPEC_PHOBOS_DEPS` captures `LIBS`, `libtool_VERSION` is set to `7:0:0`, default `GDCFLAGS` becomes `-g -O2` if unset, and `WARN_DFLAGS` combines `-Wall` with `WERROR_FLAG`.
- Header sanity checks require `stdio.h`, define `HAVE_stddef_h`/`HAVE_stdlib_h` when present, and detect Valgrind headers/macros. Requested Valgrind checking is fatal if no usable Valgrind header is found.

## State Mutated in This Chunk

- Global build mode: `enable_shared`, `enable_static`, `enable_fast_install`, `can_build_shared`, `pic_mode`, `need_locks`.
- C Libtool state: `lt_prog_compiler_*`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `dynamic_linker`, `library_names_spec`, `soname_spec`, `striplib`, `old_striplib`, `variables_saved_for_relink`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`.
- D Libtool state: `_D` variants of compiler, archive, hardcode, export, and link command variables, plus Phobos-specific PIC/shared flags.
- Feature booleans/config values: `DCFG_THREAD_MODEL`, `DCFG_ARM_EABI_UNWINDER`, `DCFG_MINFO_BRACKETING`, `DCFG_DLPI_TLS_MODID`, `DCFG_HAVE_QSORT_R`, `DCFG_HAVE_ATOMIC_BUILTINS`, `DCFG_HAVE_64BIT_ATOMICS`, `DCFG_HAVE_LIBATOMIC`, `BACKTRACE_*`, `OS_DFLAGS`, `OS_LINK_SPEC`, `LIBATOMIC`, `LIBBACKTRACE`, `LIBZ`, `LIBS`.
- Automake conditionals: `ENABLE_DARWIN_AT_RPATH_*`, `DRUNTIME_CPU_*`, `DRUNTIME_OS_*`, `ENABLE_LIBPHOBOS_*`, `ENABLE_LIBDRUNTIME_ONLY_*`, `am__EXEEXT_*`.
- Output lists and files: `ac_config_files`, `ac_config_commands`, `confcache`, `$cache_file`, `LIBOBJS`, `LTLIBOBJS`, and the generated `$CONFIG_STATUS` script.

## Dependencies

- Relies on prior chunk setup for Autoconf helper functions, `confdefs.h`, compiler variables (`CC`, `GDC`, `CPP`, `CFLAGS`, `GDCFLAGS`, `LDFLAGS`, `LIBS`), host/build/target triplet variables, Libtool helper variables (`macro_version`, `macro_revision`, `objdir`, `global_symbol_pipe`, etc.), and initial option defaults such as `enable_shared`, `enable_static`, `enable_dlopen`, `enable_libatomic`, and `enable_libbacktrace`.
- Uses external tools: shell, `sed`, `awk`, `grep`/`egrep`, `diff`, `sort`, `uniq`, `mkdir`, `chmod`, `rm`, `mv`, `ln`, `objdump`, `strip`, `nm`, `ar`, `ranlib`, `ld`, compiler drivers, and optionally `ldconfig`.
- Reads target/system files or generated project files: `/etc/ld.so.conf`, `$srcdir/../gcc/BASE-VER`, `${srcdir}/configure.tgt`, `../libbacktrace/backtrace-supported.h`, zlib headers/libraries, Valgrind headers, and system C headers such as `<link.h>`, `<unwind.h>`, and `<sys/syscall.h>`.
- Depends on Autoconf cache variables (`lt_cv_*`, `ac_cv_*`, `druntime_cv_*`) to avoid re-running probes and writes cache results back through `confcache`.

## Risks and Fragile Points

- This is generated shell with extensive platform case tables. Hand edits are risky because ordering and variable namespace conventions are assumed by later Libtool/config.status generation.
- Several probes execute compiler- or linker-generated test programs. Cross compilation maps some results to conservative values, but zlib deliberately treats cross-run inability as not found, which can force bundled zlib unless explicitly required.
- Many feature tests rely on warnings being filtered against boilerplate; compilers that emit unusual warnings can incorrectly disable PIC/static flags or compiler support.
- The D Libtool pass temporarily replaces `CC`, `CFLAGS`, and `GCC`; incomplete restoration would corrupt later C tests. This chunk restores them before libphobos-specific C probes.
- `LIBS` is cumulatively mutated by library searches; ordering matters for platforms where `-lsocket`, `-lnsl`, `-lrt`, `-lm`, `-lpthread`, or `-ldl` must appear after dependent objects.
- Host/target confusion is possible: Libtool cases generally key off `host_os`, while libdruntime feature conditionals often key off `target_cpu`, `target_os`, or `target`. Changes need to preserve the intended build/host/target distinction.
- `configure.tgt` is sourced and can set critical support variables. Failures or unexpected values there directly alter whether libphobos builds.
- The cache writer drops variables containing newlines and rewrites cache files with shell quoting assumptions that are portable but not robust for unusual values.
- The generated `config.status` bootstrap is only partially visible in this chunk; serialized variables continue past the line range, so truncation-aware review is needed before reasoning about all substitutions.

## Unresolved Cross-Chunk References

- The chunk starts mid-probe. The setup of `lt_cv_prog_compiler_rtti_exceptions`, initial Libtool variables, Autoconf helper functions, compiler discovery, option defaults, and `confdefs.h` definitions are in earlier lines.
- `phobos_cv_abs_srcdir` is used in D include paths but is defined before this chunk.
- `enable_libatomic`, `enable_libbacktrace`, `enable_dlopen`, `enable_darwin_at_rpath`, `multilib`, `multi_basedir`, `with_multisubdir`, and related top-level GCC build variables are expected from earlier configure logic.
- The full `config.status` body, substitution tables, `config.status` command handlers, generated Makefile adjustments, and final exit behavior continue after line 17275.
- The semantics of generated output templates (`Makefile.in`, `libdruntime/gcc/config.d.in`, `src/libgphobos.spec.in`, testsuite templates) are outside this chunk, so this report can identify variables prepared for substitution but not all consuming template behavior.


### chunk_29f5a952c71f_0003 lines 17276-18978

# Chunk Research: chunk_29f5a952c71f_0003

Source path: `sources/gcc/libphobos/configure`
Line range: 17276-18978

## Scope

This chunk is the final generated Autoconf/Libtool portion of `libphobos/configure`. It begins inside the shell text that will be embedded into `config.status` for libtool variable quoting, then builds the `config.status` machinery for `CONFIG_FILES`, `CONFIG_HEADERS`, and `CONFIG_COMMANDS`. It ends after optionally running `config.status` and warning about unrecognized configure options.

The chunk does not perform compiler feature probing. Its visible responsibility is materializing configure results into generated files: `config.h`, multiple Makefiles and templates, `testsuite/testsuite_flags`, and the generated `libtool` script with both default and D-language tag configuration.

## APIs And Outputs

- Appends shell code to `$CONFIG_STATUS`, which later acts as the generated `config.status` script.
- Recognizes config targets: `config.h`, `default-1`, `libtool`, `Makefile`, `libdruntime/gcc/config.d`, `libdruntime/gcc/libbacktrace.d`, `src/libgphobos.spec`, `testsuite/testsuite_flags`, `libdruntime/Makefile`, `src/Makefile`, and `testsuite/Makefile`.
- Produces temporary AWK scripts under `$ac_tmp`, especially `subs1.awk`, `subs.awk`, and `defines.awk`, to substitute `@VAR@` placeholders and `#undef`/`#define` config-header entries.
- Generates or updates configured output files from their `.in` templates and emits `creating ...` messages through `$as_echo`.
- Writes `config.h` from `config.h.in` and `confdefs.h`, preserving existing `config.h` if `diff` reports no change, and writes Automake-style `stamp-hN` files.
- Generates the executable `libtool` script at `$ofile` via a temporary `${ofile}T` file, then appends a default libtool configuration block and a D-language tag block.
- Makes `testsuite/testsuite_flags` executable.
- Post-processes `libdruntime/Makefile`, `src/Makefile`, and `testsuite/Makefile` for VPATH/multilib behavior, appends `MULTISUBDIR =`, and sources `${multi_basedir}/config-ml.in`.
- Optionally invokes `$SHELL $CONFIG_STATUS`, passing `--quiet` when `silent=yes`, unless `no_create=yes`.

## Control Flow

- Lines 17276-17440 finish libtool value preparation. D-language tag variables are delayed through `delay_single_quote_subst`; then two loops quote single-evaluated and double-evaluated values into `lt_*` variables for safe insertion into the generated libtool script.
- Lines 17442-17464 close an earlier here-document by injecting scalar values such as `ac_aux_dir`, `xsi_shell`, `lt_shell_append`, `PACKAGE`, `VERSION`, `TIMESTAMP`, `RM`, and `ofile` into `config.status`.
- Lines 17466-17497 append config-target argument handling to `config.status`. Explicit arguments populate `CONFIG_FILES`, `CONFIG_HEADERS`, or `CONFIG_COMMANDS`; if defaults are needed, unset variables fall back to `$config_files`, `$config_headers`, and `$config_commands`.
- Lines 17499-17524 create a secure temporary directory in the build tree, with cleanup traps unless debugging is enabled.
- Lines 17526-17689 build the `CONFIG_FILES` substitution engine. The script tests whether AWK supports `getline < file`, prepares `F[...]` file-substitution entries from `$ac_subst_files`, chooses a delimiter absent from `$ac_subst_vars`, emits an AWK `S[...]` substitution table, and normalizes carriage returns for Cygwin/text-mode edge cases.
- Lines 17692-17716 define VPATH cleanup when `srcdir=.` and close the conditional setup for `CONFIG_FILES`.
- Lines 17718-17824 build the `CONFIG_HEADERS` engine. It converts `confdefs.h` into `defines.awk`, storing macro values in `D[...]` and function-like macro parameters in `P[...]`; generated AWK replaces matching `#define`/`#undef` lines or comments out unresolved `#undef`s.
- Lines 17827-18113 iterate over all requested file, header, and command tags. For each tag, the code resolves input files, computes build/source directory variables, creates needed directories, and dispatches to file/header/command generation.
- Lines 17955-18050 implement `CONFIG_FILE` generation by applying sed substitutions for path variables and `INSTALL`/`MKDIR_P`, then piping through the generated AWK substitution script into `$ac_tmp/out` before atomically moving it into place.
- Lines 18051-18108 implement `CONFIG_HEADER` generation, including the unchanged-file optimization and `stamp-hN` timestamp creation.
- Lines 18116-18124 execute the `default-1` command, which sources `${multi_basedir}/config-ml.in` only when the top-level `Makefile` was regenerated.
- Lines 18125-18906 execute the `libtool` command. It creates `${ofile}T`, writes the libtool header and configuration, conditionally inserts an AIX3 `COLLECT_NAMES` workaround, splices portions of `$ac_aux_dir/ltmain.sh`, emits shell helper functions selected by `$xsi_shell` and `$lt_shell_append`, moves the temporary file to `$ofile`, marks it executable, and appends the D tag configuration.
- Lines 18907-18940 execute post-generation hooks for `testsuite/testsuite_flags` and the three multilib Makefiles.
- Lines 18942-18952 close the generated `config.status`, restore `ac_clean_files`, and fail if writing `$CONFIG_STATUS` failed.
- Lines 18954-18973 run `config.status` unless suppressed by `no_create=yes`, temporarily redirecting file descriptor 5 away from `config.log` to avoid DOS log-sharing problems.
- Lines 18974-18977 warn about unrecognized configure options when option checking remains enabled.

## State And Data Effects

- The main persistent outputs are generated files in the libphobos build tree and the generated `libtool` script.
- `$CONFIG_STATUS` is incrementally appended through many here-documents. `ac_write_fail` tracks failures and is checked before `config.status` is run.
- Temporary files include `conf$$files.sh`, `conf$$subs.sh`, `conf$$subs.awk`, `vpsed$$`, `tmp$$`, `$ac_tmp/stdin`, `$ac_tmp/out`, `$ac_tmp/config.h`, `$ac_tmp/subs1.awk`, `$ac_tmp/subs.awk`, and `$ac_tmp/defines.awk`.
- `$ac_tmp` cleanup is controlled by traps installed only when `$debug` is false. Generated libtool cleanup separately traps signals to remove `$cfgfile`.
- The file-generation loop mutates `ac_mode`, `ac_file`, `ac_file_inputs`, `configure_input`, path variables such as `ac_srcdir` and `ac_top_build_prefix`, and substitution sed fragments such as `ac_sed_extra`.
- Libtool generation relies on already-computed `lt_*` variables rather than probing again. It serializes default C/compiler linker behavior and the D-language tag values into the output script.
- Multilib post-processing temporarily sets `ml_norecursion=yes` around `. ${multi_basedir}/config-ml.in`, then clears/unsets it.

## Dependencies

- Relies on Autoconf helpers and variables defined earlier: `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_fn_mkdir_p`, `$as_echo`, `$as_dirname`, `$as_expr`, `$CONFIG_STATUS`, `$ac_config_targets`, `$ac_need_defaults`, `$config_files`, `$config_headers`, `$config_commands`, `$ac_subst_files`, `$ac_subst_vars`, `$confdefs.h`, `$srcdir`, `$ac_pwd`, `$INSTALL`, `$MKDIR_P`, `$AWK`, `$SED`, `$SHELL`, and `$debug`.
- Relies on Libtool configuration state from earlier chunks: `delay_single_quote_subst`, `sed_quote_subst`, `double_quote_subst`, `delay_variable_subst`, `macro_version`, `macro_revision`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, tool paths, linker flags, archive commands, hardcode policy variables, and their `_D` counterparts.
- Requires `$ac_aux_dir/ltmain.sh`; the generated libtool script is assembled by copying sections before and after `# Generated shell functions inserted here`.
- Depends on `${multi_basedir}/config-ml.in` for multilib expansion in top-level and subdirectory Makefiles.
- Uses standard shell utilities: `mktemp`, `mkdir`, `rm`, `sed`, `grep`, `tr`, `diff`, `mv`, `cp`, `chmod`, `expr`, `hostname`, and `uname`.
- The generated outputs are consumed by the subsequent build system: Make, libtool-driven library builds, D compiler/linker invocations, generated D config modules, the libgphobos spec file, and testsuite drivers.

## Risks And Invariants

- This is generated Autoconf/Libtool shell; quoting is the central invariant. Variables inserted into `config.status` and `libtool` must survive multiple rounds of shell, sed, and AWK evaluation.
- The delimiter-selection loops for substitutions assume a delimiter can be found that is absent from the current substitution payload. Exhaustion triggers a fatal `could not make` error.
- The AWK substitution code has a fallback path for AWK implementations without `getline < file`; that path pipes generated `cat` commands into the shell, making correct quoting of file names and substitutions important.
- `eval sed "$ac_sed_extra" "$ac_file_inputs"` is sensitive to input-file quoting. The chunk escapes single quotes in file names, but unusual shell metacharacters remain a general Autoconf portability concern.
- Temporary files named with `$$` (`conf$$*`, `vpsed$$`, `tmp$$`) can collide only within unusual concurrent same-process-directory situations, but they are not as robust as the `$ac_tmp` directory.
- The generated `libtool` file is first written as `${ofile}T` and then moved into place. If `mv` fails, the fallback removes `$ofile`, copies the temporary file, and removes the temp; a failure between these steps can leave no usable libtool.
- The `srcdir=.` VPATH cleanup deliberately rewrites generated Makefiles. Incorrect `srcdir` detection or unexpected Makefile syntax can remove or alter VPATH content.
- The Makefile post-hooks append `MULTISUBDIR =` unconditionally for the three subdirectory Makefiles before sourcing `config-ml.in`; repeated manual execution of generated commands outside normal `config.status` expectations could duplicate this line.
- The final `config.status` execution temporarily redirects descriptor 5 to `/dev/null`; the code restores it to `config.log`, and failure to do so would affect logging after this point.

## Unresolved Cross-Chunk References

- The start of the here-document that this chunk closes is before line 17276, along with most initial libtool variable collection and substitution setup.
- The values of `$config_files`, `$config_headers`, `$config_commands`, `$ac_subst_vars`, `$ac_subst_files`, and `$ac_config_targets` are established earlier.
- Most `lt_*` and `_D` variables serialized here are computed by preceding compiler/linker and Libtool probes outside this range.
- The templates consumed here (`Makefile.in`, `config.h.in`, `libdruntime/gcc/config.d.in`, `src/libgphobos.spec.in`, and related files) are outside this chunk.
- `${multi_basedir}/config-ml.in` behavior is only invoked here; its implementation and the multilib variables it mutates are outside the requested range.
- The generated `libtool` runtime behavior mostly comes from `$ac_aux_dir/ltmain.sh`, which is copied into the output script but not itself part of this source range.

