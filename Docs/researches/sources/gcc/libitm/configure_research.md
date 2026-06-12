# Research: sources/gcc/libitm/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f7a5b7c6df75_0001: lines 1-8958
- chunk_38c42bdc5c7c_0002: lines 8959-17287
- chunk_646337bdb44a_0003: lines 17288-21671

## Synthesized Findings

### chunk_f7a5b7c6df75_0001 lines 1-8958

# Chunk Research: chunk_f7a5b7c6df75_0001

Source path: `sources/gcc/libitm/configure`  
Line range: 1-8958

## Scope and Purpose

This chunk is the opening half of the generated Autoconf 2.69 `configure` script for GCC's GNU TM Runtime Library (`libitm`). It establishes portable shell behavior, parses user options, initializes `config.log` and `confdefs.h`, canonicalizes build/host/target triplets, sets Automake/libtool state, discovers compilers and binutils, and begins platform capability checks. The line range ends in the middle of the standard header probe loop, so the final config header definitions from that loop continue in the next chunk.

The script is generated code, but it exposes the package-level configuration API through command-line options and environment variables. It will ultimately create `config.h`, `Makefile`, and libtool-related outputs later in the file; this chunk prepares most of the state consumed by that later output generation.

## Public Configuration API

The user-visible API in this chunk is primarily the command-line and environment interface:

- Standard Autoconf directory and control options: `--prefix`, `--exec-prefix`, `--bindir`, `--libdir`, `--host`, `--build`, `--target`, `--srcdir`, `--cache-file`, `--config-cache`, `--help`, `--version`, `--no-create`, `--no-recursion`, and `--silent`.
- Package and GCC runtime options registered in `ac_user_opts`: `--enable-version-specific-runtime-libs`, `--enable-generated-files-in-srcdir`, `--enable-silent-rules`, `--enable-multilib`, `--with-toolexeclibdir`, `--enable-dependency-tracking`, `--enable-shared`, `--enable-static`, `--with-pic`, `--enable-fast-install`, `--with-gnu-ld`, `--enable-libtool-lock`, `--enable-darwin-at-rpath`, `--enable-maintainer-mode`, `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, `--enable-werror`, `--enable-cet`, and `--with-gcc-major-version-only`.
- Influential environment variables in this chunk include `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `CXX`, `CXXFLAGS`, `CXXCPP`, `CCAS`, `CCASFLAGS`, `LDFLAGS`, `LIBS`, `AR`, `NM`, `RANLIB`, `STRIP`, `LD`, `OBJDUMP`, `DUMPBIN`, `LLVM_CONFIG`, `MAKE`, `MAKEINFO`, `INSTALL`, `MKDIR_P`, and `CONFIG_SITE`.
- Substitution variables registered early include future libitm-specific outputs such as `ARCH_ARM_TRUE/FALSE`, `ARCH_X86_TRUE/FALSE`, `ARCH_X86_AVX_TRUE/FALSE`, `ARCH_FUTEX_TRUE/FALSE`, `link_itm`, `XCFLAGS`, `XLDFLAGS`, `config_path`, `HWCAP_LDFLAGS`, `LIBITM_BUILD_VERSIONED_SHLIB_*`, and `get_gcc_base_ver`, though most of those are assigned in later chunks.

The chunk defines reusable generated shell APIs:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` provide portable shell operations used throughout the rest of `configure`.
- `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_cxx_try_cpp`, `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, and `ac_fn_c_check_decl` wrap compiler/preprocessor/linker/run tests and cache-result assignment.
- Libtool helper state starts here, including `func_fallback_echo`, `func_echo_all`, global symbol parsing pipelines, old archive commands, reload commands, and Darwin-specific tool/link flag probes.

## Control Flow

Execution starts with M4sh bootstrap and shell normalization. The script enforces Bourne/POSIX-like behavior, finds its own path, unsets dangerous environment variables, sets `LC_ALL=C`, and may re-exec under `CONFIG_SHELL` or a discovered modern shell if the current shell fails required feature tests. It also constructs portable `echo`, `expr`, `basename`, `dirname`, symlink, and `mkdir -p` behavior.

After bootstrap, the script initializes package identity and output-substitution metadata, then parses every command-line argument. The option parser accepts long and abbreviated standard options, normalizes `--enable-*` and `--with-*` names into shell variables, records unrecognized options, validates absolute directory arguments, and sets preliminary `build`, `host`, `target`, and `cross_compiling` state.

Source discovery then locates `srcdir` by checking the directory containing `configure` and `..` against `ac_unique_file`, validates that the working directory is sane, and snapshots precious environment variables (`build_alias`, `host_alias`, `target_alias`, `CPP`, `CPPFLAGS`, `CXXCPP`) for cache consistency. Help and version requests exit before the main body.

The main body begins by registering `config.h`, then handles libitm/GCC runtime options. It validates `--enable-version-specific-runtime-libs` and `--enable-generated-files-in-srcdir` as yes/no values and derives Automake conditionals `GENINSRC_TRUE/FALSE`.

Build, host, and target canonicalization uses `install-sh`, `config.guess`, and `config.sub` discovered from `srcdir`, `srcdir/..`, or `srcdir/../..`. A key GCC runtime note in this chunk explains that top-level target becomes this library's host, so `host` and `target` normally align for the runtime. The script sets `target_alias` and may derive `program_prefix` from the target alias.

Automake setup follows: install tool discovery, build environment sanity checks, silent-rule variables, `missing`, `install_sh`, `STRIP`, `MKDIR_P`, `AWK`, `SET_MAKE`, nested variable support, package macros, and tar variables. It rejects an `rm` implementation that cannot tolerate empty `rm -f`/`rm -rf` invocations unless `ACCEPT_INFERIOR_RM_PROGRAM=yes` is set.

Multilib and install-directory logic then computes `multi_basedir`, may change `cross_compiling` from `no` to `maybe` for non-default multilib directories, registers a `default-1` config command, normalizes `--with-toolexeclibdir`, and computes `toolexecdir` and `toolexeclibdir`. With version-specific runtime libs enabled, installation goes under `$(libdir)/gcc/$(target_alias)/$(gcc_version)$(MULTISUBDIR)`. For cross-host builds it can install under `$(exec_prefix)/$(target_alias)/lib` or the user-supplied tool exec library directory. Otherwise it defaults to `$(libdir)`, with `$CC -print-multi-os-directory` appended when not `.`.

Compiler discovery and validation is extensive. C compiler selection prefers `${host_alias}-gcc`, `gcc`, `${host_alias}-cc`, `cc`, and then `cl.exe`. It verifies executable creation, executable suffix, whether programs can run, object suffix, GNU C identity, `-g` support, and an ISO C89 mode. C, C++, and assembler dependency tracking modes are tested through Automake `depcomp`; fast dependency conditionals are enabled only when dependency tracking is active and the detected mode is `gcc3`. C++ discovery similarly searches prefixed and unprefixed common C++ compiler names and sets `GXX`/`CXXFLAGS`.

Tool discovery then locates `AR`, `NM`, `RANLIB`, `MAKEINFO`, and later libtool-specific `SED`, `GREP`, `EGREP`, `FGREP`, `LD`, `DUMPBIN`, `OBJDUMP`, `LLVM_CONFIG`, `STRIP`, and Darwin tools. Cross builds warn when unprefixed tools are used with a host-prefixed toolchain expectation.

Libtool setup begins around the middle of the chunk. It records libtool macro version `2.2.7a`, checks string-printing commands, robust `sed` and grep variants, GNU/non-GNU `ld`, BSD/MS-compatible `nm`, command-line length limits, shell features, reload flags, object dump tools, platform-specific dependency library recognition, and the C preprocessor sanity. It then probes Clang/GCC LTO archive plugin support, adjusts `AR` and `RANLIB` to include `--plugin` when supported, and constructs static archive commands.

The later part of the chunk builds the global symbol extraction pipeline used by libtool preload support. It compiles a small test object, extracts symbols through `NM`/`DUMPBIN`, generates C declarations and a preloaded-symbol table, and links a test program to verify the pipeline before accepting it.

The final visible flow handles `--enable-libtool-lock`, platform linker flags for HP-UX, IRIX, Linux/kFreeBSD/powerpc/s390/sparc multilib ABIs, SCO `-belf`, and Solaris 64-bit linker modes. On Darwin/Rhapsody it discovers `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`, then probes `-single_module`, `-exported_symbols_list`, and `-force_load` support. The chunk ends after detecting ANSI C headers and entering the loop over common headers.

## State and Outputs

Important persistent or later-substituted state established in this chunk includes:

- `SHELL`, `CONFIG_SHELL`, `PATH_SEPARATOR`, `IFS`, `as_me`, `as_myself`, `as_echo`, `as_echo_n`, `as_ln_s`, `as_mkdir_p`, `as_tr_cpp`, and `as_tr_sh` for portable script execution.
- `PACKAGE_*`, `PACKAGE`, `VERSION`, `ac_default_prefix`, install directory variables, and `program_transform_name`.
- `build`, `host`, `target`, `build_cpu/vendor/os`, `host_cpu/vendor/os`, `target_cpu/vendor/os`, `target_alias`, `ac_tool_prefix`, and `cross_compiling`.
- `ac_config_headers` includes `config.h`; `ac_config_commands` includes `default-1` and `depfiles` by this chunk.
- `GENINSRC_TRUE/FALSE`, `AMDEP_TRUE/FALSE`, `am__fastdepCC_TRUE/FALSE`, `am__fastdepCXX_TRUE/FALSE`, `am__fastdepCCAS_TRUE/FALSE`, `BUILD_INFO_TRUE/FALSE`, and `SET_MAKE` are Automake conditional/substitution state.
- `multi_basedir`, `toolexecdir`, `toolexeclibdir`, and `multi_os_directory` define runtime library installation paths.
- `CC`, `CFLAGS`, `CPP`, `CXX`, `CXXFLAGS`, `CCAS`, `CCASFLAGS`, `EXEEXT`, `OBJEXT`, `GCC`, `GXX`, `CCDEPMODE`, `CXXDEPMODE`, and `CCASDEPMODE` define compiler behavior for the generated build.
- `AR`, `AR_FLAGS`, `NM`, `RANLIB`, `STRIP`, `LD`, `DUMPBIN`, `OBJDUMP`, `MAKEINFO`, `LLVM_CONFIG`, `LN_S`, `SED`, `GREP`, `EGREP`, and `FGREP` define external tool commands.
- Libtool state includes `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `lt_cv_path_LD`, `lt_cv_path_NM`, `lt_cv_nm_interface`, `max_cmd_len`, `reload_cmds`, `deplibs_check_method`, `file_magic_cmd`, `plugin_option`, `old_archive_cmds`, `old_postinstall_cmds`, `lock_old_archive_extraction`, `global_symbol_pipe`, `global_symbol_to_cdecl`, and Darwin-specific `_lt_dar_*` variables.
- `confdefs.h` is created and populated with `PACKAGE_*`, `PACKAGE`, `VERSION`, and, by the end of this chunk, `STDC_HEADERS` if the ANSI C header checks pass. Additional `HAVE_*` common-header definitions start at the boundary and finish in the next chunk.

The script also creates and removes many temporary files: `config.log`, `confdefs.h`, `conftest.*`, `conftest.dir`, `conftest.make`, `confinc`, `confmf`, test archives such as `conftest.a`, and test dynamic libraries on Darwin. The trap registered in this chunk ensures temporary files and `config.log` diagnostics are handled on exit.

## Dependencies

This chunk depends on standard POSIX-ish shell utilities and GCC tree auxiliary scripts:

- Shell and core utilities: `sh`, optional `bash`/`ksh`/`sh5`, `sed`, `grep`, `egrep`/`grep -E`, `fgrep`/`grep -F`, `expr`, `basename`, `dirname`, `mkdir`, `rm`, `ln`, `cp`, `mv`, `sort`, `uniq`, `diff`, `tr`, `hostname`, `uname`, `pwd`, `ls`, `sleep`, and `cat`.
- GCC/Autotools helper files: `install-sh` or equivalent, `config.guess`, `config.sub`, `missing`, `depcomp`, and `ltmain.sh` from the source or parent directories.
- Build tools: C compiler, C++ compiler, assembler-through-CC, archiver, name lister, ranlib, strip, linker, objdump, make, and makeinfo.
- Platform-specific optional tools: `/usr/bin/file`, `getconf`, `sysctl`, `sysconfig`, `llvm-config`, `dumpbin`, `link -dump`, `dsymutil`, `nmedit`, `lipo`, `otool`, and `otool64`.
- Compiler-provided metadata commands: `$CC -print-multi-os-directory`, `$CC -print-prog-name`, and `$CC -print-file-name`.

The generated test programs rely on standard C headers and compiler/linker behavior. Runtime execution tests are skipped or interpreted differently when `cross_compiling=yes`.

## Risks and Edge Cases

- Because this is generated shell, variable quoting and command construction are highly sensitive. Several paths are validated or rejected, but user-supplied tool variables such as `CC`, `AR`, `RANLIB`, `LD`, and flags are intentionally executed as shell commands.
- Cache integrity is strict only for `ac_precious_vars` in this chunk. Changing cached precious environment variables causes a hard error requiring `make distclean` or cache removal.
- Cross-compilation state can be `maybe` before executable-run checks. Mis-specified `--host` or multilib state can cause a native build to be treated as cross or a cross build to attempt running target executables.
- Tool-prefix fallback can silently use unprefixed tools after warning. In cross builds, this risks mixing host and target binutils if the prefixed tools are incomplete.
- `toolexeclibdir` depends on `$CC -print-multi-os-directory` before all later target feature checks have run. A compiler wrapper or wrong multilib-adjusted `CC` can produce an incorrect install directory.
- The script aborts for unsafe source/build directory names and for old/broken `rm`, `sed`, `grep`, `ld`, or preprocessor behavior. This is intentional but can surprise unusual environments.
- LTO plugin discovery mutates `AR` and `RANLIB` by appending `--plugin` only if the tool advertises plugin support. A tool that supports plugins but has misleading help output may skip this optimization; a tool that accepts the option but fails later can break archive creation.
- Libtool symbol parsing depends on `NM`/`DUMPBIN` output shape. The script tests the pipeline, but obscure toolchains can still produce accepted output that later behaves incorrectly for C++ or visibility-heavy objects.
- Darwin-specific probes compile and link small dylibs/archives. Their results are sensitive to deployment target, linker version, and toolchain stderr behavior because non-empty stderr can cause a probe to be rejected.
- The line range ends while the common-header loop is open. `HAVE_SYS_TYPES_H`, `HAVE_SYS_STAT_H`, `HAVE_STDLIB_H`, `HAVE_STRING_H`, `HAVE_MEMORY_H`, `HAVE_STRINGS_H`, `HAVE_INTTYPES_H`, `HAVE_STDINT_H`, and `HAVE_UNISTD_H` definitions are visible as the intended loop targets, but their actual `confdefs.h` writes continue beyond this chunk.

## Unresolved Cross-Chunk References

- Substitution variables registered near the top but not assigned in this chunk include `ARCH_ARM_*`, `ARCH_X86_*`, `ARCH_X86_AVX_*`, `ARCH_FUTEX_*`, `HAVE_HWCAP_*`, `HWCAP_LDFLAGS`, `LIBITM_BUILD_VERSIONED_SHLIB_*`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `XCFLAGS`, `XLDFLAGS`, `link_itm`, `config_path`, `libtool_VERSION`, and `get_gcc_base_ver`.
- Options listed in help but not implemented within this line range include the libitm-specific behavior for `--enable-linux-futex`, `--enable-tls`, `--enable-symvers`, `--disable-werror`, `--enable-cet`, maintainer mode, Darwin `@rpath`, shared/static libtool mode, PIC, and fast-install decisions.
- Final `config.status` generation, Makefile creation, libtool script generation, cache writing, and command substitutions are outside this chunk.
- The common-header detection loop starts at line 8954 and continues past line 8958; the loop body and resulting `HAVE_*` macros must be read in the next chunk.
- The saved `save_CFLAGS` state is set in this chunk for later restoration after configuration-specific flag tests, but restoration is outside the current range.


### chunk_38c42bdc5c7c_0002 lines 8959-17287

# Chunk Research: chunk_38c42bdc5c7c_0002

Source path: `sources/gcc/libitm/configure`  
Line range: 8959-17287

## Scope

This chunk is a generated Autoconf/Libtool shell-script section. It starts at the tail of a header check, then runs most of Libtool's C and C++ tag configuration, and finally returns to libitm-specific feature checks for headers, integer types, mmap support, endianness, pthreads, Linux futexes, and the beginning of the thread-local storage runtime probe. The range ends mid-C test program at line 17287.

## APIs And Generated Interfaces

- Public configure options handled here:
  - `--enable-shared`, `--enable-static`, and `--enable-fast-install` normalize per-package yes/no/list arguments into `enable_shared`, `enable_static`, and `enable_fast_install`.
  - `--with-pic` sets `pic_mode`.
  - `--enable-darwin-at-rpath` controls Darwin install names using `@rpath`.
  - `--enable-maintainer-mode` sets `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE`, `MAINTAINER_MODE_FALSE`, and `MAINT`.
  - `--enable-linux-futex` accepts `yes`, `no`, or `default`.
  - `--enable-tls` accepts `yes` or `no`, defaulting to `yes`.
- Generated config definitions emitted into `confdefs.h` include `HAVE_DLFCN_H`, `LT_OBJDIR`, `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`, selected `HAVE_*` header/function macros, `SIZEOF_*` macros, `HAVE_MMAP_FILE`, `HAVE_MMAP_DEV_ZERO`, `HAVE_MMAP_ANON`, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`, and `HAVE_BROKEN_POSIX_SEMAPHORES`.
- Generated config commands are appended through `ac_config_commands="$ac_config_commands libtool"` and later `gstdint.h`, causing later chunks to materialize `libtool` and `gstdint.h`.
- The chunk relies on Autoconf helper APIs defined outside this chunk, including `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_compute_int`, `ac_fn_cxx_try_cpp`, and `ac_fn_cxx_try_link`.

## Control Flow

- Lines 8959-8981 finish header probing for `dlfcn.h`, defining `HAVE_DLFCN_H` when compilation succeeds.
- Lines 8988-9185 initialize Libtool options and object-directory state. They default dynamic loading and Win32 DLL support off, parse shared/static/fast-install flags, set `LIBTOOL_DEPS`, force the repository-local `libtool`, choose `.libs` or `_libs` for `LT_OBJDIR`, and apply an AIX `COLLECT_NAMES` workaround.
- Lines 9202-10029 initialize the C tag and test compiler capabilities. They set defaults for `CC`, `LTCC`, `LTCFLAGS`, `LD`, and `ac_objext`; derive `cc_basename`; optionally locate the `file` command for `file_magic` dependency checks; build compile/link boilerplate samples; choose and test `-fno-builtin`, `-fno-rtti`, `-fno-exceptions`, PIC flags, static link flags, and `-c -o`; and fall back to hard-link locking warnings when needed.
- Lines 10036-11241 build the C linker model. The large `case $host_os` tree chooses shared-library commands, export-symbol commands, hardcode/runpath behavior, undefined-symbol policy, whole-archive behavior, and platform-specific library conventions for GNU ld and native linkers. It then determines whether `-lc` must be added explicitly to archive commands.
- Lines 11399-12229 determine C dynamic-linker characteristics and hardcode behavior. The script extracts GCC library search directories, initializes shared-library naming variables, selects per-host dynamic linker/version naming rules, possibly probes Linux `DT_RUNPATH` behavior with `objdump`, and derives `hardcode_action` plus fast-install implications.
- Lines 12236-12738 perform optional dynamic loading checks. Because `enable_dlopen` was initialized to `no` earlier in this chunk, the normal path here sets `enable_dlopen`, `enable_dlopen_self`, and `enable_dlopen_self_static` to `unknown`; if enabled by earlier context, it can probe `load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, and `dld_link`, including executable self-dlopen tests.
- Lines 12756-12837 detect library stripping support and finalize whether shared/static libraries will be built for the C tag, including AIX-specific shared/static namespace handling.
- Lines 12846-15927 configure the C++ Libtool tag when a usable `CXX` exists. This includes C++ preprocessor sanity checks, C++-specific linker discovery, shared-library command selection, compiler pre/post dependency extraction from verbose link output, C++ PIC/static/`-c -o` probes, export-symbol command selection, `-lc` checks, dynamic-linker characteristics, hardcode-action computation, and restoration of the C compiler/linker environment.
- Lines 15940-15984 register the `libtool` config command, set Darwin conditional make variables, parse maintainer mode, and set `libtool_VERSION=1:0:0`.
- Lines 15987-16178 check standard C headers, `time.h`/`sys/time.h`, `string.h`/`strings.h`, and individual headers: `unistd.h`, `semaphore.h`, `sys/time.h`, `sys/auxv.h`, and `malloc.h`.
- Lines 16183-16579 locate a usable integer-type header for generated `gstdint.h`. The control flow tries complete `stdint.h`/`inttypes.h` variants, incomplete variants, `u_intXX_t` styles, and finally manual size detection, appending size macros and scheduling `gstdint.h` generation.
- Lines 16584-16722 detect mmap capabilities. If `sys/mman.h` or `mmap` is missing, all mmap modes are disabled; otherwise host blacklists and a compile probe for `MAP_ANON`/`MAP_ANONYMOUS` determine file, `/dev/zero`, and anonymous mmap support.
- Lines 16725-16947 determine endianness through Apple universal build detection, `sys/param.h`, `limits.h`, object-file string scanning while cross-compiling, or a runtime union test.
- Lines 16952-17006 require pthread support, preferring `-pthread` and falling back to `-lpthread`, then check `strtoull`, `memalign`, `posix_memalign`, and `getauxval`.
- Lines 17009-17125 mark Darwin POSIX semaphores as broken and decide Linux futex support from target pattern, user option, syscall availability, `pthread_tryjoin_np`, and a warning path for non-NPTL systems.
- Lines 17128-17287 start the TLS support check. The cross-compile branch uses link-only `__thread` tests, optional shared-object link tests, and restored `CFLAGS`/`LDFLAGS`; the native branch starts with run tests for `__thread`, static linking, and pthread-linked TLS isolation. The chunk ends inside the pthread TLS runtime test.

## State And Side Effects

- The script mutates many global shell variables consumed by later Libtool generation: `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `LIBTOOL`, `LIBTOOL_DEPS`, `objdir`, `can_build_shared`, `libext`, `with_gnu_ld`, `lt_prog_compiler_*`, `archive_cmds`, `archive_expsym_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `variables_saved_for_relink`, `striplib`, and `old_striplib`.
- C++ tag variables are maintained separately with `_CXX` suffixes, including `archive_cmds_CXX`, `postdeps_CXX`, `compiler_lib_search_dirs_CXX`, `lt_prog_compiler_pic_CXX`, `hardcode_action_CXX`, `LD_CXX`, and `GCC_CXX`.
- Temporary files and directories are repeatedly created and removed: `conftest.*`, `conftest`, `conftest.err`, `conftest.exp`, `out/`, `.libs`, object/executable probes, and platform-specific temporary export/version files embedded in generated command strings.
- The chunk temporarily changes `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `CC`, `LD`, `GCC`, `CXXCPP`, `ac_ext`, `ac_compile`, and `ac_link`, generally saving and restoring them around tests. Some deliberate final state remains, such as `LIBS` gaining `-lpthread` if needed.
- Output is written to `confdefs.h`, `config.log` via file descriptor 5, and configure stdout/stderr via `$as_echo`. The generated command variables later drive actual `libtool` script emission outside this chunk.

## Dependencies

- Shell tools: `sed`, `awk`, `grep`/`egrep`, `sort`, `uniq`, `diff`, `expr`, `tr`, `ln`, `touch`, `mkdir`, `rmdir`, `chmod`, `strings`, `dump`, `objdump`, `ldconfig`, `file`, `nm`, `ar`, `ranlib`, and platform tools such as `a2ixlibrary`, `cygpath`, `emxexp`, `emximp`, and vendor compilers when relevant.
- Compiler/linker behavior: GCC/G++, vendor C/C++ compilers, GNU ld/native ld, Apple linker behavior, `-print-search-dirs`, `-print-multi-os-directory`, `-print-prog-name=ld`, verbose link output formats, PIC/static options, and shared-library support.
- System headers and APIs: `dlfcn.h`, standard C headers, `sys/time.h`, `strings.h`, `stdint.h`, `inttypes.h`, `sys/inttypes.h`, `sys/mman.h`, `sys/syscall.h`, `unistd.h`, `pthread.h`, `semaphore.h`, `sys/auxv.h`, `malloc.h`, `dlopen`-family APIs, `mmap`, pthread creation/join APIs, futex/gettid syscalls, and `__thread` TLS support.
- Host/target triplet variables control most branches: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `with_multisubdir`, `MACOSX_DEPLOYMENT_TARGET`, `HPUX_IA64_MODE`, `cross_compiling`, and user-supplied configure cache variables.

## Risks

- This is generated configure code with dense global state and ordering assumptions. Moving tests or changing variable names can corrupt Libtool output because many later checks depend on values set earlier in this chunk.
- Many platform branches are historical or rarely exercised. Fixes for one OS/compiler combination can silently break another because `archive_cmds*` strings are shell fragments evaluated later by libtool.
- Several probes infer correctness from warnings matching previously captured boilerplate. Different compiler diagnostics, localized messages, or wrapper tools can produce false negatives.
- The C++ dependency extraction parser depends on verbose link output token order and the appearance of `conftest.$objext`; compiler output format changes can misclassify predeps, postdeps, or library search paths.
- Host blacklists for mmap, futexes, semaphores, and runpath behavior encode assumptions rather than full runtime verification. Cross builds especially rely on compile/link success and host pattern guesses.
- The pthread detection mutates `LIBS` with `-lpthread` on fallback. If a later check expects pristine libraries, behavior depends on this side effect.
- Darwin `@rpath` defaults depend on deployment target and host OS string matching. Incorrect target strings can create install names incompatible with the deployment target.
- The line range ends in the middle of a runtime TLS test, so the final `gcc_cv_have_tls` result and any resulting macro/conditional writes are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 8959 define the Autoconf helper functions, initial compiler variables, `save_CFLAGS`, `ltmain`, `need_locks`, tool variables (`AR`, `NM`, `OBJDUMP`, `STRIP`, etc.), and earlier header/cache state used here.
- The chunk begins inside a header-check loop, so the complete list of headers being checked before `dlfcn.h` is in the previous chunk.
- The actual `libtool` and `gstdint.h` config-command bodies are registered here but emitted later, outside this range.
- The TLS runtime test that starts at lines 17267-17287 continues in the next chunk; the final TLS decision, possible `HAVE_TLS`-style definitions, and post-test `CFLAGS` restoration need the following chunk.
- Later configure output substitution, Makefile conditionals, and generated file creation consume the state accumulated here but are not visible in this chunk.


### chunk_646337bdb44a_0003 lines 17288-21671

# Chunk Research: chunk_646337bdb44a_0003

Source path: `sources/gcc/libitm/configure`
Line range: 17288-21671

## Scope Summary

This chunk covers the late feature-detection and output-generation phase of the generated `libitm` Autoconf script. It starts at the end of the TLS probe, then checks compiler/linker visibility features, discovers the linker, computes linker flags, selects symbol-versioning support, detects target assembler and atomic capabilities, applies target-specific configuration from `configure.tgt`, emits configure cache data, validates Automake conditionals, and writes the generated `config.status` script.

The final third of the chunk is generated `config.status` body text. It contains the runtime machinery used after configure completes to instantiate `config.h`, `Makefile`, `testsuite/Makefile`, `libitm.spec`, `libtool`, dependency files, multilib support, and `gstdint.h`.

## APIs And Generated Entry Points

- Feature probes and preprocessor defines:
  - Completes the TLS check and defines `HAVE_TLS` when `--enable-tls` and `gcc_cv_have_tls` are both yes.
  - Checks C attribute support and defines `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, and `HAVE_ATTRIBUTE_ALIAS`.
  - Checks assembler CFI support and defines `HAVE_AS_CFI_PSEUDO_OP`.
  - Determines the C++ ABI mangling code for `size_t` and defines `MANGLE_SIZE_T`.
  - Checks `__sync_val_compare_and_swap` and 64-bit variants, defining `HAVE_SYNC_BUILTINS` and `HAVE_64BIT_SYNC_BUILTINS`.
  - Checks x86 AVX/RTM and PowerPC/s390 HTM assembler support, defining `HAVE_AS_AVX`, `HAVE_AS_RTM`, and `HAVE_AS_HTM`.
  - Checks ELF-style weak reference behavior and defines `HAVE_ELF_STYLE_WEAKREF`.

- Linker and versioning setup:
  - Handles `--with-gnu-ld`, discovers `LD` from `$CC -print-prog-name=ld` or `PATH`, and sets `with_gnu_ld` from `lt_cv_prog_gnu_ld`.
  - Tests `-mclear-hwcap` and sets `HWCAP_LDFLAGS` plus `HAVE_HWCAP_TRUE/FALSE`; clears those flags again when compiling with `__AVX__`.
  - Detects GNU gold, mold, and Wild linkers and converts linker version text to numeric `libitm_gnu_ld_version`.
  - Accepts `--enable-symvers={yes,no,gnu*,sun}`, resolves it to `gnu`, `sun`, or `no`, validates shared libgcc availability, and defines `LIBITM_GNU_SYMBOL_VERSIONING` for GNU-style symbol versions.
  - Sets Automake conditionals `LIBITM_BUILD_VERSIONED_SHLIB_*`.

- Target and build flags:
  - Sources `${srcdir}/configure.tgt`, errors out on `UNSUPPORTED`, and applies target-provided `XCFLAGS`.
  - Processes `--enable-werror` and appends `-Wall`/`-Werror` to `XCFLAGS` when using GCC.
  - Processes `--enable-cet={yes,no,auto}` for Linux x86 hosts, probes `setssbsy` and `-fcf-protection`, and appends `-fcf-protection -mshstk` when CET is enabled.
  - Builds `link_itm` for `libitm.spec` based on `enable_shared`.
  - Sets architecture conditionals `ARCH_ARM`, `ARCH_X86`, `ARCH_X86_AVX`, and `ARCH_FUTEX`.
  - Handles `--with-gcc-major-version-only` by choosing either raw base-version text or major-version extraction.

- Generated `config.status` interfaces:
  - Supports `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, and `--header=FILE[:TEMPLATE]`.
  - Accepts generated targets `config.h`, `Makefile`, `testsuite/Makefile`, `libitm.spec`, and command targets `default-1`, `depfiles`, `libtool`, and `gstdint.h`.
  - Emits shell helpers such as `as_fn_error`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.

## Control Flow

The feature-detection flow is linear but cache-aware. Each probe first checks its `*_cv_*` cache variable, otherwise writes a temporary `conftest`, compiles, links, or runs it through Autoconf helpers such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, and `ac_fn_c_try_run`, then removes temporary files and records a yes/no result. Successful probes append `#define` lines to `confdefs.h`; failed required probes call `as_fn_error`.

The linker path starts from user input and GCC introspection. If GCC reports an absolute linker path, the script canonicalizes it and uses it directly. Otherwise it searches `PATH`, optionally preferring GNU or non-GNU ld according to `--with-gnu-ld`. Once `LD` is fixed, later hardware-capability and symbol-version checks depend on that same linker identity and version.

Symbol versioning is resolved in stages. A user `yes` is only meaningful when shared libraries and an `LD` are available. GNU ld defaults to `gnu`; Solaris 2 defaults to `sun`; unsupported targets become `no`. If symbol versioning remains enabled, the script verifies shared `libgcc_s`, applies minimum GNU ld version checks, allows gold/mold/Wild as GNU-compatible, and otherwise emits warnings before disabling versioning.

Target configuration is intentionally delayed until after size and linker checks. The script sources `configure.tgt`, applies `XCFLAGS`, then performs target-sensitive probes for atomic builtins and assembler instruction support. This ordering lets `configure.tgt` influence compiler flags used by the atomic and assembly tests.

After feature detection, the script writes the cache twice in this chunk: once before warning/CET processing and once before final `config.status` generation. Each cache-write block filters variables containing newlines, serializes `*_cv_*` values, compares against `$cache_file`, and atomically replaces the cache where possible.

The `config.status` generation path writes a new executable shell script, embeds the current configuration and substitution variables, then optionally executes it unless `no_create=yes`. The generated script parses its own options, recreates configure on `--recheck`, creates a private temporary directory, builds AWK scripts for `@VAR@` substitutions and `config.h` defines, instantiates requested files/headers, runs command hooks, and exits through `as_fn_exit`.

## State And Data Flow

- `confdefs.h` accumulates compile-time feature macros used to generate `config.h`.
- `CFLAGS` and `LDFLAGS` are repeatedly saved and restored around probes. Notable temporary values include `-Werror`, `-mclear-hwcap`, `-lgcc_s`, `-march=zEC12`, and CET flags.
- `XCFLAGS` collects target and policy flags for later Makefile substitution: target `XCFLAGS`, optional `-Wall`, optional `-Werror`, `XPCFLAGS`, and optional CET flags.
- `LD`, `with_gnu_ld`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `libitm_ld_is_gold`, `libitm_ld_is_mold`, `libitm_ld_is_wild`, and `libitm_gnu_ld_version` describe linker identity and drive versioned-library decisions.
- `enable_symvers` evolves from user input or default `yes` into one of `gnu`, `sun`, or `no`.
- `HWCAP_LDFLAGS`, `SECTION_LDFLAGS`, and `OPT_LDFLAGS` collect linker flags for generated Makefiles. The visible `--gc-sections` test is effectively unreachable under the condition `with_gnu_ld = notbroken`.
- Automake conditional pairs use the `NAME_TRUE` empty-string / `NAME_FALSE='#'` convention to include or comment out Makefile fragments.
- `ac_config_files` accumulates output templates: `Makefile`, `testsuite/Makefile`, and `libitm.spec`.
- `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, and `CONFIG_COMMANDS` drive final file and command instantiation.
- The generated `gstdint.h` command consumes earlier type-probe variables such as `acx_cv_header_stdint`, `acx_cv_type_int*_t`, `ac_cv_type_uint64_t`, `ac_cv_type_uintptr_t`, and `ac_cv_sizeof_void_p`.

## Dependencies

This chunk depends on Autoconf shell helpers and variables defined earlier in the file: `as_fn_error`, `as_fn_append`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_decl`, `as_echo`, `as_lineno`, `cross_compiling`, `host`, `target`, `target_cpu`, `target_os`, `enable_shared`, `cache_file`, `no_create`, and many substitution variables.

It depends on external build tools and shell commands: `$CC`, `$LD`, `$AWK`, `$SED`, `$GREP`, `$EGREP`, `$FGREP`, `$ECHO`, `tr`, `diff`, `mv`, `cmp`, `chmod`, `mkdir`, `mktemp`, `expr`, and the platform shell. Compiler and linker behavior are tested by compiling small C/C++ snippets.

It depends on GCC/libitm source-tree files outside this chunk: `${srcdir}/configure.tgt`, `${multi_basedir}/config-ml.in`, `ltmain.sh` through `$ltmain`, `config.h.in`, `Makefile.in`, `testsuite/Makefile.in`, and `libitm.spec.in`.

It depends on Libtool state prepared earlier, including `macro_version`, `macro_revision`, `enable_static`, `pic_mode`, `archive_cmds`, C and C++ tag variables, relink variables, hardcode settings, and many `lt_*` quoted variants.

It depends on Automake conditionals set earlier for `GENINSRC`, `AMDEP`, `am__fastdepCC`, `am__fastdepCXX`, `am__fastdepCCAS`, `BUILD_INFO`, `ENABLE_DARWIN_AT_RPATH`, and `MAINTAINER_MODE`; this chunk validates those but does not define them.

## Risks And Edge Cases

- The first line of the chunk is inside the TLS probe cleanup path. The full setup for `enable_tls`, `gcc_cv_have_tls`, pthread flags, and save/restore state is in the previous chunk.
- The hardware-capability test assigns `LDFLAGS="$LFLAGS -mclear-hwcap"`, using `LFLAGS` rather than the saved `LDFLAGS`. This may be inherited generated-code behavior, but locally it looks like a typo or legacy variable dependency.
- The `--gc-sections` test is guarded by `with_gnu_ld = notbroken`, while normal GNU ld detection sets `with_gnu_ld=yes`. As visible here, the test is disabled by construction and the surrounding comments explicitly describe it as broken.
- Linker-version parsing assumes the last field of `$LD --version` is a dotted numeric version after stripping date-like suffixes. Nonstandard linker banners can produce misleading `libitm_gnu_ld_version` values, although gold/mold/Wild get separate compatibility checks.
- Cross-compiling changes probe behavior. For ELF-style weakrefs the script guesses yes for most hosts but no for old Darwin; for the disabled `--gc-sections` run test it would have assumed yes.
- Several probes use `-Werror`, so compiler warnings about ignored attributes or unsupported options become hard feature failures. That is intentional for attributes but can be sensitive to compiler diagnostics.
- CET `auto` requires both `-fcf-protection` support and `__SSE2__`; unusual x86 configurations without SSE2 will disable CET even if the assembler knows `setssbsy`.
- `--enable-cet=yes` only checks assembler support for `setssbsy`; the final flags also include `-fcf-protection -mshstk`, so compilers lacking those options can still fail later.
- The generated `config.status` performs many shell substitutions through `sed`, `awk`, and `eval`. Values containing quotes, backslashes, command substitutions, or newlines are carefully escaped in generated code, but this remains a high-risk area for portability.
- `gstdint.h` generation uses conservative guard macros and typedef fallbacks. Incorrect earlier type-probe results would become a generated public compatibility header problem.

## Unresolved Cross-Chunk References

- TLS setup and the beginning of the visibility/linker macro expansion are before line 17288.
- The full initialization of Autoconf helpers, cache variables, compiler variables, Libtool variables, and substitution lists occurs in earlier chunks.
- Definitions of `GENINSRC`, `AMDEP`, fast dependency conditionals, Darwin rpath, maintainer mode, build info, `enable_linux_futex`, `ARCH`, `XPCFLAGS`, and many type-probe variables are outside this range.
- `configure.tgt` supplies `ARCH`, `UNSUPPORTED`, `XCFLAGS`, and target-specific settings but is not part of this source span.
- The generated `config.status` uses templates and helper files outside this chunk: `config.h.in`, Makefile templates, `libitm.spec.in`, `ltmain.sh`, and `config-ml.in`.
- This report covers only this chunk report. It does not merge adjacent reports and does not mark any checklist item complete.

