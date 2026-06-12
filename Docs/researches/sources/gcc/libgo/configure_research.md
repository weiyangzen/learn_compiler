# Research: sources/gcc/libgo/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8719a3ada049_0001: lines 1-9146
- chunk_049a47fc61bd_0002: lines 9147-17485
- chunk_4a4d965ce3d3_0003: lines 17486-19005

## Synthesized Findings

### chunk_8719a3ada049_0001 lines 1-9146

# Chunk Research: chunk_8719a3ada049_0001

Source path: `sources/gcc/libgo/configure`
Line range: 1-9146

## Scope and Role

This chunk is the opening half of the generated `configure` script for GCC's `libgo` runtime. It covers Autoconf/M4sh bootstrap, command-line option parsing, source/build directory discovery, config logging and cache setup, canonical build/host/target detection, Automake setup, C and Go compiler discovery, dependency tracking, maintainer mode, and the beginning of Libtool configuration through the C compiler shared-library capability probe.

The visible range is mostly generated Autoconf 2.69, Automake, and Libtool 2.2.7a machinery. It declares many libgo-specific output substitutions near the top, but most libgo-specific OS/architecture/library feature decisions occur after line 9146.

## Visible APIs and Entry Points

- The script itself is the top-level configure entry point invoked by `/bin/sh` or a better shell selected through `CONFIG_SHELL`.
- M4sh helper functions defined here include `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
- Autoconf C-test helpers defined here include `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_member`, `ac_fn_c_check_type`, and `ac_fn_c_compute_int`.
- Libtool helper state and functions begin in this chunk, including `func_fallback_echo`, `func_echo_all`, global symbol pipe construction, and compiler flag probes for PIC/static/shared-library support.
- User-facing options parsed or documented in this chunk include `--enable-multilib`, `--enable-silent-rules`, `--enable-dependency-tracking`, `--enable-maintainer-mode`, `--enable-shared`, `--enable-static`, `--enable-fast-install`, `--disable-libtool-lock`, `--disable-werror`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--without-libffi`, `--without-libatomic`, and `--with-system-libunwind`.
- Tool variables discovered or initialized here include `CC`, `GOC`, `GOFLAGS`, `CCAS`, `CCASFLAGS`, `STRIP`, `MKDIR_P`, `AWK`, `SED`, `GREP`, `EGREP`, `FGREP`, `LD`, `RANLIB`, `OBJCOPY`, `OBJDUMP`, `AR`, `NM`, `DUMPBIN`, `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, `OTOOL64`, and `CPP`.

## Core State

- Package identity is initialized as `PACKAGE_NAME=package-unused`, `PACKAGE_TARNAME=libgo`, `PACKAGE_VERSION=version-unused`, with `ac_unique_file=Makefile.am`.
- `ac_subst_vars` declares the output substitution surface for later `config.status` generation. This includes generic build variables plus libgo-specific variables such as `GOOS`, `GOARCH`, `ALLGOOS`, `ALLGOARCH`, `GO_LIBCALL_*`, `GO_SYSCALL_*`, `SPLIT_STACK`, `GO_SPLIT_STACK`, `LIBFFI`, `LIBATOMIC`, `PTHREAD_LIBS`, `NET_LIBS`, and OS conditionals like `LIBGO_IS_LINUX_TRUE/FALSE`.
- `ac_user_opts` records the accepted option names. Unknown options are either warned or fatal depending on `--enable-option-checking`.
- `ac_precious_vars` in this visible range preserves `build_alias`, `host_alias`, `target_alias`, `CPP`, and `CPPFLAGS` for environment/cache consistency checks.
- `cross_compiling` is initialized as `no`, may become `maybe` from `--host` or multilib state, and is resolved by attempting to run a compiled C test program.
- Build identity is canonicalized through `config.guess` and `config.sub`, then split into `build_cpu/vendor/os`, `host_cpu/vendor/os`, and `target_cpu/vendor/os`.
- Automake state includes `AM_DEFAULT_VERBOSITY`, `AM_V`, `AM_DEFAULT_V`, `DEPDIR`, `AMDEP_TRUE/FALSE`, `CCDEPMODE`, `CCASDEPMODE`, and fast dependency conditionals.
- Libtool state initialized before line 9146 includes `macro_version=2.2.7a`, `macro_revision=1.3134`, `enable_dlopen=yes`, `enable_win32_dll=no`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `need_locks`, `max_cmd_len`, `global_symbol_pipe`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, and `lt_prog_compiler_static`.

## Control Flow

- Startup first normalizes the shell environment: Bourne compatibility, echo/printf behavior, `PATH_SEPARATOR`, `IFS`, script self-location, unsafe environment variables, locale, `CDPATH`, and possible re-exec through `CONFIG_SHELL`.
- Command-line parsing handles short and long Autoconf options, installation directory variables, package-specific `--enable-*` and `--with-*` options, environment assignments, old host-alias positional arguments, and unknown-option policy.
- The script validates installation directories, determines the working directory, locates `srcdir`, verifies `Makefile.am`, records precious environment variables, and can emit help/version output before doing tests.
- `config.log` is opened early. A trap records cache variables, output variables, `confdefs.h`, signal state, and exit status before removing temporary `conftest*`, `confdefs*`, and configured clean files.
- Site and cache files are loaded after `confdefs.h` gets package defines. Cache values are checked against current precious environment values to avoid stale incompatible configuration results.
- Multilib defaults to enabled. `multi_basedir` is derived from `srcdir`, `with_target_subdir`, and `with_multisrctop`; `cross_compiling` may be set to `maybe` for non-default multilib subdirectories.
- Auxiliary scripts are located in `srcdir`, `srcdir/..`, or `srcdir/../..`; `config.sub` is tested before canonicalizing build, host, and target triples.
- Automake probes installation helpers, `strip`, thread-safe `mkdir -p`, `awk`, `make` behavior, nested variables, dependency include syntax, dependency-tracking mode, and maintainer mode.
- C compiler selection searches prefixed and unprefixed `gcc`, `cc`, and `cl.exe`, then verifies the compiler can build and run executables, computes `EXEEXT` and `OBJEXT`, detects GNU C, default `CFLAGS`, ISO C89 flags, and `-c -o` behavior.
- Go compiler selection switches `ac_ext` to `go`, sets compile/link commands using `GOC`, searches for prefixed and unprefixed `gccgo`, logs its version, then restores C test state and sets `GOFLAGS="-g -O2"`.
- Libtool setup discovers robust `sed`/`grep`, linker, archiver, symbol lister, object dumper, and Darwin tools; computes maximum command length and dependency-library recognition strategy; checks symbol extraction through `nm`/`dumpbin`; and starts compiler feature probes for no-builtin flags, PIC flags, static flags, `-c -o`, hard-link locking, and shared-library linker support.
- The chunk ends immediately after initializing shared-library support variables and `export_symbols_cmds`, before the host-specific shared-library command matrix is populated.

## Dependencies

- The script depends on POSIX-ish shell behavior but contains extensive compatibility fallbacks for older Bourne shells, zsh, ksh, Solaris utilities, MSYS, DJGPP, and other platform-specific quirks.
- It depends on standard build tools discovered from `PATH`: `hostname`, `uname`, `sed`, `grep`, `egrep`, `fgrep`, `awk`, `make`, `mkdir`, `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, compilers, linkers, archivers, symbol tools, and Darwin binary tools when relevant.
- C compiler tests use generated `conftest.c`, `confdefs.h`, `CPPFLAGS`, `CFLAGS`, `LDFLAGS`, and `LIBS`, and write diagnostics through file descriptor 5 into `config.log`.
- Go compiler tests depend on `gccgo` or a user-supplied `GOC`, but this visible range only finds and versions the tool; deeper Go feature probes are later.
- Libtool logic depends on platform triples from `host_os`, `host_cpu`, `build_os`, `GCC`, `cc_basename`, `LD`, `NM`, `AR`, `RANLIB`, `OBJDUMP`, `MAGIC_CMD`, `FILE`, and compiler/linker behavior.
- Later `config.status` output depends on `ac_config_headers=config.h`, `ac_config_commands` entries such as `default-1` and `depfiles`, and the full `ac_subst_vars` list populated across later chunks.

## Risks and Invariants

- This is generated code; manual edits are risky because ordering matters. Autoconf and Libtool macros intentionally share global variables such as `ac_ext`, `ac_compile`, `ac_link`, `LIBS`, `CFLAGS`, `LDFLAGS`, `IFS`, and `cross_compiling`.
- Shell quoting is a core invariant. Many paths are quoted, but generated sections still rely on `eval`, sed-escaped values, and temporary files. Unusual source/build paths can break older toolchains, and Libtool explicitly warns about whitespace in `pwd`.
- Cache consistency is strict for precious variables. Reusing a cache with changed `CPP` or `CPPFLAGS` can abort configuration.
- Cross compilation is sensitive: if `--host` is omitted but compiled test programs cannot run, configure errors; if multilib sets `cross_compiling=maybe`, later runtime probes must avoid unsafe execution.
- Tool fallback can silently select unprefixed tools during cross builds and only warn once via `ac_tool_warned`. This can lead to host tools being used for target artifacts if the prefixed toolchain is incomplete.
- Dependency tracking probes execute compiler and make fragments in temporary directories. Broken depmodes or warning-only compilers can yield false positives or disable fast dependency tracking.
- The visible Go compiler search contains a suspicious generated assignment at line 4527: `ac_cv_prog_GOC="$ac_tool_prefix}gccgo"` has a mismatched brace. This branch is only reached in a fallback prefixed-compiler search, but if exercised it could produce an invalid `GOC`.
- Libtool shared/static/PIC decisions are highly platform-specific. A failed PIC probe clears `lt_prog_compiler_pic` and sets `lt_prog_compiler_can_build_shared=no`; a failed static probe clears `lt_prog_compiler_static`.
- The chunk ends mid-Libtool flow after shared-library probe initialization, so state such as `archive_cmds`, `archive_expsym_cmds`, `allow_undefined_flag`, and `runpath_var` is deliberately incomplete here.

## Unresolved Cross-Chunk References

- The host-specific Libtool shared-library support matrix starts after line 9146. Variables initialized at the end of this chunk are not meaningful until that later case logic fills in linker commands and policies.
- Libgo-specific configuration variables declared in `ac_subst_vars` are mostly not assigned in this range. `GOOS`, `GOARCH`, OS conditionals, syscall/libcall file selections, split-stack state, libffi/libatomic choices, pthread/network/math libraries, and static-link tests require later chunks.
- `--disable-werror`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--without-libffi`, `--without-libatomic`, and `--with-system-libunwind` are accepted/documented here but their main behavior is after this range.
- `config.status` generation, Makefile/config header substitution, and final validation of conditional variables are outside this chunk.
- C header/function/member/type probes are defined here as reusable helpers, but most project-specific calls using them occur later.
- The report cannot determine the final values of `LIBTOOL`, `enable_shared`, `enable_static`, `CPP`, `GOOS`, or `GOARCH` from this range alone because later logic may override or complete them.


### chunk_049a47fc61bd_0002 lines 9147-17485

# Chunk Research: chunk_049a47fc61bd_0002

Source path: `sources/gcc/libgo/configure`  
Line range: 9147-17485

## Scope And Purpose

This chunk covers the late libtool setup for `libgo/configure`, the Go-language libtool tag setup, and the first half of libgo-specific platform probing before the generated `config.status` body starts. It begins inside the generic C libtool shared-library/linker configuration, computes dynamic-linker and hardcoding behavior, probes `dlopen` and strip support, reports shared/static library choices, then switches to Go test sources and repeats analogous libtool decisions for `gccgo`.

The second major section configures libgo install paths, optional libffi/libatomic usage, `GOOS`/`GOARCH`, split-stack and linker capabilities, OS libraries, pthreads, headers, functions, types, endianness, unwind support, assembler features, and static-link support. The final visible section starts emitting `config.status`, including target registration and extensive variable quoting for libtool and Go-tag substitution.

## APIs And Generated Interfaces

The chunk exports or prepares libtool configuration state for both the default C tag and the Go tag:

- Shared-library command variables: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, and their `_GO` counterparts.
- Static/archive variables: `old_archive_cmds_GO`, `old_archive_from_new_cmds`, `old_archive_from_new_cmds_GO`, `whole_archive_flag_spec`, and `whole_archive_flag_spec_GO`.
- Linker and runtime-path variables: `allow_undefined_flag`, `no_undefined_flag`, `export_dynamic_flag_spec`, `hardcode_libdir_flag_spec`, `hardcode_action`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, and matching `_GO` variables where libtool keeps a tagged value.
- Build-mode decisions: `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `striplib`, and `old_striplib`.

It writes preprocessor definitions into `confdefs.h`, including:

- `USE_LIBFFI` when libffi support is enabled.
- `USING_SPLIT_STACK` when C compilation and mixed split/non-split linking both work.
- `LINKER_SUPPORTS_SPLIT_STACK` when `$GOC -Wl,--help` advertises split-stack adjustment support.
- `WORDS_BIGENDIAN` or `AC_APPLE_UNIVERSAL_BUILD` from the endianness probe.
- `HAVE_GETIPINFO`, `HAVE_*` header/function/type macros, `HAVE_STRUCT_DIRENT_D_TYPE`, `HAVE_LOFF_T`, `HAVE_OFF64_T`, `HAVE_STRUCT_EXCEPTION`, `SETCONTEXT_CLOBBERS_TLS`, `EH_FRAME_FLAGS`, `HAVE_AS_COMDAT_GAS`, `HAVE_AS_X86_PCREL`, `HAVE_AS_X86_64_UNWIND_SECTION_TYPE`, and `HAVE_AS_X86_AES`.

It sets Automake conditional substitutions:

- `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`.
- `USE_LIBFFI_TRUE/FALSE`.
- OS-family conditionals such as `LIBGO_IS_DARWIN`, `LIBGO_IS_LINUX`, `LIBGO_IS_BSD`, `LIBGO_IS_HURD`, and others.
- `LIBGO_IS_X86_TRUE/FALSE`, `USING_SPLIT_STACK_TRUE/FALSE`, `GOC_IS_LLGO_TRUE/FALSE`, `HAVE_SYS_MMAN_H_TRUE/FALSE`, `HAVE_STRERROR_R_TRUE/FALSE`, `HAVE_WAIT4_TRUE/FALSE`, `HAVE_STAT_TIMESPEC_TRUE/FALSE`, and `HAVE_STATIC_LINK_TRUE/FALSE`.

It registers generated outputs and commands:

- `ac_config_commands` gains `libtool` and `default`.
- `ac_config_files` gains `Makefile`, `testsuite/Makefile`, and `testsuite/libgo-test-support.exp`.
- `CONFIG_STATUS` defaults to `./config.status` and is emitted as an executable Autoconf 2.69 script.

## Control Flow

The opening libtool branch decides whether to use the GNU ld interface. It first adjusts `with_gnu_ld` for special hosts, then either follows a GNU-ld case tree or a native-linker case tree. Each branch assigns platform-specific shared-library commands, rpath behavior, symbol export handling, library naming behavior, and hardcoding behavior. The case matrix covers AIX, AmigaOS, BeOS, Cygwin/MinGW, Darwin, GNU/Linux, NetBSD, Solaris, SCO/System V, HP-UX, IRIX, OpenBSD, OS/2, and other legacy systems.

After shared-library command selection, the script checks whether `-lc` must be explicitly added to archive commands. It compiles a simple test, runs the configured archive command in verbose mode, greps for ` -lc `, caches the result, and restores temporary variables.

The dynamic-linker block first derives `sys_lib_search_path_spec` from `$CC -print-search-dirs` for GCC, normalizing path separators, multilib directories, and duplicate paths. It initializes default naming and dynamic-loader variables, then applies a large `host_os` case tree to set `version_type`, `library_names_spec`, `soname_spec`, `shlibpath_var`, default loader search paths, postinstall commands, and `hardcode_into_libs`. Linux-like systems additionally probe whether `LD_LIBRARY_PATH` overrides `RUNPATH` and append `/etc/ld.so.conf` contents to `sys_lib_dlsearch_path_spec`.

The hardcoding block reduces the earlier platform state to `hardcode_action`: `relink`, `immediate`, or `unsupported`. That decision can force `enable_fast_install=no` or make fast install needless.

The `dlopen` block runs only when `enable_dlopen=yes`. It selects host-specific APIs (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) and libraries (`-ldl`, `-ldld`, `-lsvld`) through function and library probes. When `dlopen` is selected, it builds and may run a test program that calls `dlopen(0, ...)` and probes for `fnord` or `_fnord`; a second run repeats the test with the static flag if self-dlopen works.

The strip block recognizes GNU strip and Darwin strip modes. The library-build reporting block then reconciles `can_build_shared`, `enable_shared`, and `enable_static`, with AIX-specific adjustments.

The script next restores C compiler variables, switches `ac_ext` to `go`, uses `GOC` or `gccgo` as the Go compiler, and initializes Go libtool test code. It saves compile/link boilerplate, sets `GCC=yes` for gccgo-style behavior, derives `cc_basename`, and sets `archive_cmds_need_lc_GO=no`.

The Go libtool tag repeats compiler capability checks: no-builtin flags, `-fno-rtti -fno-exceptions`, PIC flag selection and validation, static flag validation, `-c -o` support, and hard-link locking fallback. It then repeats the shared-library/linker matrix with `_GO` variables, checks explicit `-lc` need for Go archive commands, computes `hardcode_action_GO`, and restores the original C compiler state.

Libgo-specific configuration follows. It selects `AWK`, enables `WERROR` for GCC unless disabled, parses version-specific runtime-library and toolexeclibdir options, and computes `glibgo_toolexecdir`/`glibgo_toolexeclibdir` using cross-host state and `$GOC -print-multi-os-directory`.

Optional library sections process `--with-libffi` and `--with-libatomic`, setting convenience-library paths or disabling them. The host triple is mapped to `GOOS`, OS conditionals are set, and unknown hosts are fatal. The host triple is also mapped to `GOARCH`, with compile-time probes for x86 width/x32, MIPS ABI and endianness, PPC64 endianness, RISC-V width, S390 width, and SPARC width. Unknown architecture mapping is fatal.

Runtime/platform probes then set syscall source-file variables, OS-specific C flags, Solaris hardware-capability assembler flags, Solaris x86 linker flags, split-stack flags, llgo detection, math and socket libraries, pthread flags/libs, context/time libraries, byte order, unwind IP-info support, headers, functions, directory support, Linux syscalls, file-offset types, long-double math functions, semaphore timed wait, matherr, x86 compiler flags, epoll layout constants, stat timestamp style, `struct exception`, setcontext/TLS behavior, `.eh_frame` flags, assembler feature macros, and static-link support.

The final visible control flow writes `confcache`, updates `$cache_file` if needed, registers config files and commands, normalizes `LIBOBJS`/`LTLIBOBJS`, validates that all Automake conditionals were defined, then starts writing `config.status`. The emitted `config.status` includes shell initialization, helper functions, argument parsing, target dispatch for `config.h`, `depfiles`, `libtool`, `Makefile`, testsuite files, and default commands, plus the beginning of init commands and libtool variable quoting.

## State And Data Flow

The chunk mutates many global configure variables. Important incoming state includes `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `target_os`, `build`, `with_gnu_ld`, `GCC`, `CC`, `GOC`, `LD`, `NM`, `STRIP`, `RANLIB`, `AR`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `pic_mode`, `cache_file`, `srcdir`, `with_cross_host`, `with_multisubdir`, and Autoconf helper functions.

State is frequently saved and restored around probes:

- `LDFLAGS`, `CFLAGS`, `CPPFLAGS`, and `LIBS` are temporarily extended for compile/link tests.
- `CC`, `GCC`, and `ac_ext` switch between C and Go-tag contexts, then return to C.
- `allow_undefined_flag` and `allow_undefined_flag_GO` are temporarily cleared during verbose archive-command tests.
- `libdir` is temporarily set to `/foo` for Linux `RUNPATH` detection.
- `CFLAGS`/`LIBS` are temporarily replaced with pthread flags when probing `sem_timedwait` and setcontext/TLS behavior.

Generated files and temporary files include `conftest.*`, `conftest1.c`, `conftest2.c`, `conftest.s`, `confcache`, `$cache_file`, `confdefs.h`, `config.log`, and `config.status`. The script also creates and removes temporary directories for `-c -o` tests and symlink/copy fallback detection.

The libtool data flow is cumulative. Early platform cases fill command strings and hardcoding flags; later generic logic consumes those flags to derive `archive_cmds_need_lc`, dynamic-linker behavior, `hardcode_action`, fast-install policy, and finally quoted values embedded into `config.status` for libtool script generation. The Go tag mirrors this with `_GO` variables but still shares some global settings such as `runpath_var`, `shlibpath_overrides_runpath`, and `can_build_shared`.

The libgo platform data flow starts from canonical triples and compile probes, derives `GOOS`, `GOARCH`, OS/architecture conditionals, feature macros in `confdefs.h`, and substitution variables consumed by `Makefile.in`, testsuite templates, libgo runtime source selection, and generated `config.h`.

## Dependencies

The chunk depends on standard Autoconf shell helpers and configured tool variables: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_member`, `ac_fn_c_check_type`, `ac_fn_c_compute_int`, `as_fn_error`, `as_fn_append`, `as_fn_arith`, `$as_echo`, and `$as_tr_sh`/`$as_tr_cpp`.

External command dependencies include `sed`, `awk`, `grep`, `egrep`, `sort`, `uniq`, `diff`, `dump`, `objdump`, `strings`, `expr`, `tr`, `ln`, `mkdir`, `chmod`, `mv`, `cat`, `rm`, `basename`, `dirname`, `hostname`, `uname`, the configured C compiler, the Go compiler (`$GOC`/`gccgo`), linker, assembler, archiver, `nm`, `strip`, and platform tools such as `ldconfig`, `cygpath`, `dump`, `lipo`/`otool` variables, or OS-specific import/export utilities when relevant.

File and directory dependencies visible in this chunk include:

- `${srcdir}/go/syscall/libcall_${GOOS}.go`, `${srcdir}/go/syscall/libcall_${GOOS}_${GOARCH}.go`, `${srcdir}/go/syscall/syscall_${GOOS}.go`, and `${srcdir}/go/syscall/syscall_${GOOS}_${GOARCH}.go` for source selection.
- `../libffi/libffi_convenience.la` and libffi include directories when libffi is enabled.
- `../libatomic/libatomic_convenience.la` and `../libatomic/.libs` for libatomic and RISC-V pthread probing.
- `/etc/ld.so.conf` on Linux-like hosts for runtime loader search paths.
- Host headers such as `sys/epoll.h`, `sys/socket.h`, `ucontext.h`, `pthread.h`, many Linux networking headers, and directory headers.
- Template outputs `Makefile`, `testsuite/Makefile`, and `testsuite/libgo-test-support.exp`.

## Risks And Edge Cases

The platform case matrices are dense and order-sensitive. Many branches rely on historical host patterns, linker versions, compiler basenames, and architecture-specific quirks. A small change to `host_os`, `cc_basename`, `with_gnu_ld`, or `GCC` can select a completely different link recipe.

The Go libtool tag mostly duplicates the C libtool logic but is not perfectly isolated. Variables such as `runpath_var`, `shlibpath_overrides_runpath`, `can_build_shared`, `libext`, and `shrext_cmds` can be shared or overwritten across tag setup, so incorrect ordering can affect both C and Go outputs.

Several probes execute generated programs unless cross-compiling: `dlopen` self-tests, endianness, and setcontext/TLS behavior. Cross-compiling uses guesses or conservative defaults for some of these paths, which can differ from the target runtime.

The Linux `/etc/ld.so.conf` parser runs shell commands from awk-controlled include expansion and simplifies entries with sed. It is suitable for normal system config files but fragile for unusual include patterns, quoting, or distribution-specific syntax.

The setcontext/TLS probe creates a pthread, uses `getcontext`, `makecontext`, and `setcontext`, and exits based on a TLS variable. It has target-specific cross-compiling guesses for 64-bit Solaris x86, but native failures can reflect runtime environment restrictions rather than a simple libc property.

Assembler feature probes are broad and mostly warning/error-grep based. Toolchains that emit localized diagnostics, unusual warnings, or accept-but-ignore syntax may be misdetected.

Many feature checks append libraries directly to `LIBS` when found, such as `-lucontext`, `-lrt`, `-lsocket`, `-lnsl`, and `-lsendfile`. The order of these checks matters for later link tests and final substitution.

The cache-writing code discards cache variables containing newlines and updates `$cache_file` atomically only when possible. Unusual cached values can be warned about and unset, changing subsequent rechecks.

The `config.status` generation embeds many configure-time variables after layered shell, sed, and double-eval quoting. The logic is designed for Autoconf inputs, but paths or variable values containing unusual quotes, backslashes, newlines, or shell metacharacters remain a high-complexity area.

The requested range ends while `config.status` is still being emitted. The actual file/template instantiation loops, libtool command body, default command body, and final execution/cleanup are later in the source file.

## Unresolved Cross-Chunk References

The chunk begins in the middle of libtool setup. Earlier initialization of compiler, linker, symbol-pipe, archive, reload, PIC, Darwin, and Autoconf helper variables is outside this range.

The main Autoconf helper functions used by compile/link/run/header/type probes are defined before line 9147. This chunk emits some helper definitions into `config.status`, but those are for the generated script, not the currently running configure logic.

The `enable_darwin_at_rpath`, `_lt_dar_*`, `lt_cv_ld_force_load`, `lt_prog_compiler_*`, `global_symbol_pipe`, `macro_version`, and many libtool substitution variables are consumed here but primarily established earlier.

The semantic consumers of `GOOS`, `GOARCH`, `GO_LIBCALL_*`, `GO_SYSCALL_*`, `OSCFLAGS`, `SPLIT_STACK`, `GO_SPLIT_STACK`, `NET_LIBS`, `PTHREAD_CFLAGS`, `PTHREAD_LIBS`, `SIZEOF_STRUCT_EPOLL_EVENT`, and generated `HAVE_*` macros are in `Makefile.in`, `config.h` users, libgo runtime sources, and testsuite templates outside this chunk.

Architecture lists in comments reference other files that must be kept in sync when adding a new Go architecture: `libgo/go/go/build/syslist.go`, `goarch.sh`, `gcc/testsuite/go.test/go-test.exp`, `libgo/go/cmd/cgo/main.go`, `libgo/match.sh`, `libgo/testsuite/gotest`, and multiple runtime/syscall Go files.

The emitted `config.status` body continues beyond line 17485, so the exact substitution loops, generated libtool script body, output-file writes, and final invocation behavior are not fully visible in this chunk.


### chunk_4a4d965ce3d3_0003 lines 17486-19005

# Chunk Research: chunk_4a4d965ce3d3_0003

Source: `sources/gcc/libgo/configure`  
Line range: 17486-19005

## Scope

This chunk is the closing `config.status` construction and execution tail of the generated `libgo/configure` script. It writes the machinery that later instantiates configured files, configured headers, Automake dependency placeholders, the generated `libtool` script with its `GO` tag, and final multilib Makefile adjustments. After finishing the generated `config.status` body, it optionally runs `config.status` and emits warnings for unrecognized options.

## APIs And Entry Points

- Main generated output: `$CONFIG_STATUS`, normally `./config.status`, receives shell code through multiple here-documents and sed/awk-generated fragments.
- Runtime entry point produced by this chunk: executing `$SHELL $CONFIG_STATUS [--quiet]` when `no_create` is not `yes`.
- Config-status modes handled in the emitted script:
  - `:F` for files listed in `CONFIG_FILES`, such as Makefiles.
  - `:H` for headers listed in `CONFIG_HEADERS`, such as `config.h`.
  - `:C` for command hooks listed in `CONFIG_COMMANDS`, notably `default-1`, `depfiles`, `libtool`, and `default`.
- Generated helper scripts/data:
  - `$ac_tmp/subs.awk` and `$ac_tmp/subs1.awk` for `@VAR@` substitution in configured files.
  - `$ac_tmp/defines.awk` for substituting `#define` and commenting unresolved `#undef` entries in configured headers.
  - `vpsed`, `tmp`, and Automake dependency dummy files as short-lived generated files during config command execution.
  - `${ofile}T` as the temporary libtool output before being moved to `$ofile`.
- Libtool helper functions emitted into the generated `libtool` script include `func_dirname`, `func_basename`, `func_dirname_and_basename` for XSI shells, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, `func_len`, and `func_append`.

## Control Flow

1. Lines 17486-17506 install cleanup traps unless debugging is enabled, then create a private temporary directory using `mktemp -d` or a fallback `mkdir` path.
2. Lines 17508-17664 emit the `CONFIG_FILES` substitution setup. The configure script converts `ac_subst_vars` into an awk associative array `S`, chooses a delimiter not present in the substitution stream, handles long values by splitting around 148 characters, normalizes carriage returns for Cygwin-like shells, and defines a `VPATH` scrubber when `srcdir` is `.`.
3. Lines 17666-17772 emit the `CONFIG_HEADERS` setup. It transforms `confdefs.h` into `defines.awk`, preserving macro parameters and backslash-newline continuations, then emits awk logic that rewrites matching `#define` or `#undef` lines in header templates.
4. Lines 17775-17880 begin the generated `config.status` processing loop. It combines `CONFIG_FILES`, `CONFIG_HEADERS`, and `CONFIG_COMMANDS` into tagged arguments, parses colon-separated output/input pairs, resolves template files from the build tree or `$srcdir`, prepares `configure_input`, creates output directories, and computes build-directory prefixes.
5. Lines 17881-18051 finish per-file path setup and implement the `:F` and `:H` modes. File generation applies path substitutions, datarootdir compatibility substitutions, optional `extrasub`, and the awk substitution script before moving `$ac_tmp/out` into place. Header generation runs `defines.awk`, avoids rewriting unchanged headers, and writes Automake `stamp-hN` files.
6. Lines 18053-18160 dispatch `:C` command hooks. `default-1` sources `${multi_basedir}/config-ml.in` when the top-level `Makefile` was regenerated. `depfiles` scans generated Automake Makefiles for dependency include files and creates missing dummy files under `$(DEPDIR)`.
7. Lines 18161-18942 implement the `libtool` config command. It writes a temporary libtool script header and base configuration, copies the first part of `$ac_aux_dir/ltmain.sh`, injects shell-specific helper functions, appends the rest of `ltmain.sh`, installs the completed script as `$ofile`, makes it executable, and appends the `GO` tag-specific configuration block.
8. Lines 18943-18970 implement the `default` config command. For newly generated subdirectory Makefiles in `$SUBDIRS`, it removes Automake's simulated VPATH expression and appends the top-level `MULTISUBDIR =` assignment.
9. Lines 18973-18979 close the generated `config.status` script, restore `ac_clean_files`, and hard-fail if any write to `$CONFIG_STATUS` failed.
10. Lines 18981-19005 optionally run `config.status`, temporarily redirecting file descriptor 5 away from `config.log` for DOS compatibility, then warn about unrecognized options if option checking is enabled.

## State And Data Flow

- Temporary state flows through `tmp`, `ac_tmp`, `cfgfile`, `$ac_tmp/out`, `$ac_tmp/stdin`, `$ac_tmp/config.h`, `conf$$subs.sh`, and `conf$$subs.awk`. The exit trap removes `$ac_tmp` on normal or signal-triggered exit.
- `ac_subst_vars` is serialized into `conf$$subs.awk`, then into `$ac_tmp/subs.awk`. That awk script maps each configured variable name to its final value and substitutes only recognized `@NAME@` tokens.
- `confdefs.h` is the source of configured header definitions. Its `#define` lines become `D[macro]` values and optional `P[macro]` parameter strings in `defines.awk`.
- Per-output path variables are recomputed for each `ac_file`: `ac_dir`, `ac_dir_suffix`, `ac_top_builddir_sub`, `ac_top_build_prefix`, `ac_srcdir`, `ac_top_srcdir`, `ac_abs_srcdir`, `ac_abs_top_srcdir`, `ac_abs_builddir`, and `ac_abs_top_builddir`.
- Install path substitutions are normalized per output through `ac_INSTALL` and `ac_MKDIR_P`, with relative tools prefixed by `ac_top_build_prefix`.
- Datarootdir compatibility state uses `ac_datarootdir_hack` and `ac_datarootdir_seen` to warn about old templates and expand `@datadir@`, `@docdir@`, `@infodir@`, `@localedir@`, `@mandir@`, and `${datarootdir}` when needed.
- Libtool generation consumes a large set of `lt_*`, `enable_*`, host/build, compiler, linker, archiver, symbol, runtime-path, and hardcoding variables computed in earlier chunks. It first emits default/C-like libtool configuration variables, then appends a separate `GO` tag block using `_GO`-suffixed variables.
- `depfiles` reads `DEPDIR`, `am__include`, and `am__quote` from generated Makefiles and materializes missing dependency files as `# dummy`.
- Final status state is carried by `ac_write_fail`, `no_create`, `silent`, `ac_cs_success`, `ac_config_status_args`, `ac_unrecognized_opts`, and `enable_option_checking`.

## Dependencies

- Shell helpers and variables defined before this chunk: `as_fn_error`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `$as_echo`, `$as_dirname`, `$as_expr`, `$as_me`, `$LINENO`, `$debug`, `$SHELL`, `$CONFIG_STATUS`, `$CONFIG_FILES`, `$CONFIG_HEADERS`, `$CONFIG_COMMANDS`, `$srcdir`, `$ac_pwd`, `$AWK`, `$RM`, and many substitution/configuration variables.
- External tools used directly in this range include `mktemp`, `mkdir`, `rm`, `tr`, `grep`, `sed`, `awk`, `diff`, `mv`, `cat`, `expr`, `chmod`, `cp`, `hostname` or `uname`, and the configured shell.
- Input files expected to exist when relevant: `confdefs.h`, configured templates such as `Makefile.in`/header `.in` files, generated Makefiles for depfile scanning, top-level `Makefile` for `MULTISUBDIR`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- Platform/shell dependencies include Cygwin carriage-return behavior, zsh `NO_GLOB_SUBST`, DOS `config.log` descriptor behavior, DJGPP mixed line-ending handling, XSI shell parameter expansion support, and AIX 3 `COLLECT_NAMES` behavior.

## Risks And Edge Cases

- This is generated Autoconf/libtool shell code. Manual edits in `configure` are likely to be overwritten by regeneration from `configure.ac`, Automake, or libtool inputs.
- The substitution machinery depends on delimiter selection and nested here-doc quoting. Values containing unusual delimiter-like text, shell metacharacters, quotes, backslashes, or very long lines are handled defensively but remain high-risk for portability regressions.
- `eval sed "$ac_sed_extra" "$ac_file_inputs"` and the earlier `eval set` for quoted `CONFIG_FILES` are sensitive to quoting bugs in file names and template lists. The script escapes single quotes in inputs, but DOS-style paths with colons are explicitly unsupported for template lookup.
- `CONFIG_FILE` output creation removes the destination before moving `$ac_tmp/out`. A failed `mv` or interrupted run can leave the generated file absent.
- Header generation intentionally avoids rewriting unchanged headers, but still writes `stamp-hN`. Incorrect `config_headers` ordering would produce wrong stamp names.
- The `depfiles` hook only recognizes Automake Makefiles by scanning for a generated-by-Automake marker and parses include lines with sed patterns. Nonstandard Makefile formatting can skip dummy dependency creation.
- The `default` multilib hook writes fixed temporary files named `vpsed` and `tmp` in the current directory and assumes subdirectory Makefiles are writable; concurrent configuration in the same build directory would be unsafe.
- The libtool block depends on many earlier probes. Missing or malformed values for `_GO` variables, `ltmain.sh`, `$ofile`, `$host_os`, `$xsi_shell`, or `$lt_shell_append` can produce a broken or non-executable libtool script.
- The final `config.status` execution deliberately closes and reopens fd 5 around `config.log`; failures in that handoff can obscure config-status logging on unusual shells or file systems.

## Unresolved Cross-Chunk References

- The opening of `$CONFIG_STATUS` and definitions of `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `config_headers`, `SUBDIRS`, `ofile`, `multi_basedir`, `ltmain`, and all `lt_*`/`*_GO` variables are produced in earlier chunks.
- The actual semantic meaning of the emitted libtool variables is determined by earlier libtool probe chunks; this range only serializes their final values into the generated `libtool` script.
- Which templates and headers are instantiated depends on earlier `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, and `AC_CONFIG_COMMANDS` setup outside this chunk.
- The `config-ml.in` behavior sourced by `default-1` is external to this file and must be reviewed separately to understand multilib Makefile expansion.
- The final build effects of the generated `Makefile`, header, depfile, and libtool outputs occur after `config.status` runs and are outside this source range.

