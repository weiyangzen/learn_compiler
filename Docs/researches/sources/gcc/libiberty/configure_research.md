# Research: sources/gcc/libiberty/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ac0e2c15e984_0001: lines 1-9561
- chunk_58af1c413010_0002: lines 9562-9659

## Synthesized Findings

### chunk_ac0e2c15e984_0001 lines 1-9561

# Chunk Research: chunk_ac0e2c15e984_0001

Source path: `sources/gcc/libiberty/configure`  
Line range: 1-9561

## Scope And Purpose

This chunk contains nearly all of the generated GNU Autoconf 2.69 `configure` script for GCC's `libiberty` library. It covers shell portability bootstrap, command-line option parsing, cache and log setup, compiler/tool discovery, host/build/target canonicalization, C feature probes, libiberty replacement-object selection, and the first large part of generated `config.status` creation. The file has 9659 lines total; this chunk ends while the generated `config.status` `CONFIG_FILE` substitution pipeline is still being written.

The script's public surface is the executable `configure` entry point. Its observable outputs include `config.log`, optional `config.cache` updates, `confdefs.h` during configuration, `xhost-mkfrag`, `Makefile`, `testsuite/Makefile`, `config.h`, and `config.status`. It also sets many Makefile substitution variables, especially `LIBOBJS`, `LTLIBOBJS`, `PICFLAG`, `CET_HOST_FLAGS`, `INSTALL_DEST`, `target_header_dir`, `host_makefile_frag`, `pexecute`, and tool variables such as `CC`, `CPP`, `AR`, `RANLIB`, `INSTALL`, `MAKEINFO`, and `PERL`.

## APIs And Entry Points

The top-level API is the shell command-line interface implemented by `configure`. It accepts standard Autoconf directory and control options plus libiberty/GCC-specific options listed in `ac_user_opts`: `--with-target-subdir`, `--with-build-subdir`, `--with-cross-host`, `--with-newlib`, `--enable-maintainer-mode`, `--enable-multilib`, `--enable-install-libiberty`, `--enable-largefile`, and `--enable-cet`.

Reusable generated shell helpers are defined early and reused throughout:

- `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, and `as_fn_arith` provide portable shell primitives.
- `as_fn_error` reports an error to stderr and optionally `config.log`, then exits.
- C probe helpers `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_try_link`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_preproc`, `ac_fn_c_compute_int`, `ac_fn_c_check_type`, `ac_fn_c_check_func`, and `ac_fn_c_check_decl` encapsulate temporary `conftest` generation and update cache variables.

The chunk also emits a second generated API: `config.status`. It writes a standalone shell script with options such as `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file`, `--header`, `--quiet`, and positional tags `config.h`, `Makefile`, `testsuite/Makefile`, and `default`.

## Control Flow

The script begins with M4sh shell normalization: it switches zsh into sh emulation, detects echo/printf behavior, determines `PATH_SEPARATOR`, normalizes `IFS`, finds its own path, strips hostile environment variables, sets locale variables to `C`, and optionally re-executes under `CONFIG_SHELL`. It then probes shell capabilities such as `expr`, `basename`, `dirname`, symlink support, and `mkdir -p`.

Initialization sets package metadata, `ac_unique_file=xmalloc.c`, default installation directories, default include snippets, substitution variables, recognized user options, and precious cache variables. Command-line parsing then walks every argument, supports abbreviated Autoconf options, assigns `--enable-*` and `--with-*` values, rejects invalid names, warns or errors on unrecognized options depending on `--enable-option-checking`, validates absolute directory arguments, and infers `cross_compiling=maybe` when `--host` is supplied without `--build`.

Autoconf setup locates `srcdir`, handles `--help`, initializes `config.log`, installs cleanup traps, loads optional site files, reads `config.cache`, and checks that precious variables have not changed incompatibly. The main body then:

1. Establishes C compile/preprocess/link command templates.
2. Computes `libiberty_topdir` from source/build/target subdir options and finds auxiliary scripts such as `install-sh`, `config.guess`, `config.sub`, and `move-if-change`.
3. Processes maintainer mode, `makeinfo`, and `perl`.
4. Canonicalizes build, host, and target triplets with `config.sub` and splits each into CPU/vendor/OS fields.
5. Finds `ar`, `ranlib`, and `CC`, preferring host-prefixed tools but falling back to unprefixed tools with cross-tool warnings.
6. Handles `--enable-multilib` and `--enable-install-libiberty`.
7. Verifies the C compiler, executable suffix, object suffix, GNU-compiler status, debug flag support, ISO C89 mode, preprocessor sanity, `grep`, and `egrep`.
8. Probes headers, feature-test macros, large-file settings, LTO plugin support for `ar`/`ranlib`, warning flags, `-c -o` support, `const`, `inline`, byte order, and config header generation.
9. Selects install program, host makefile fragments, PIC/shared-library behavior, sanitizer suppression, CET flags, Solaris hardware-capability flags, and emits `xhost-mkfrag`.
10. Performs libiberty-specific header/type/function/declaration/runtime probes and updates `confdefs.h` and `LIBOBJS`.
11. Writes the cache, normalizes `LIBOBJS` into Automake-style `${LIBOBJDIR}` substitutions, and starts writing `config.status`.

At line 9561, the script is inside the generated `config.status` body, specifically building the sed and awk pipeline that instantiates `CONFIG_FILES`. That pipeline has not yet finished in this chunk.

## State And Data

Important state variables include:

- Build identity: `build`, `host`, `target`, `*_alias`, `*_cpu`, `*_vendor`, `*_os`, `cross_compiling`, and `gcc_no_link`.
- Toolchain state: `CC`, `CFLAGS`, `CPP`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `AR`, `RANLIB`, `LLVM_CONFIG`, `AR_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`, `GCC`, `EXEEXT`, and `OBJEXT`.
- Generated substitutions: `ac_subst_vars`, `ac_subst_files`, `ac_config_headers`, `ac_config_files`, `ac_config_commands`, `DEFS`, `LIBOBJS`, and `LTLIBOBJS`.
- Libiberty build decisions: `funcs`, `checkfuncs`, `vars`, `setobjs`, `CHECK`, `target_header_dir`, `INSTALL_DEST`, `host_makefile_frag`, `PICFLAG`, `NOASANFLAG`, `CET_HOST_FLAGS`, `HWCAP_CFLAGS`, and `pexecute`.
- Cache variables: many `ac_cv_*`, `libiberty_cv_*`, `clang_cv_*`, and `acx_cv_*` values are read from or written to `config.cache`.
- Temporary files: `conftest.*`, `confdefs.h`, `confcache`, `temp-frag`, `xhost-mkfrag`, `conf$$*`, and `./confXXXXXX` config-status temp directories.

`LIBOBJS` is central mutable state. The script adds replacement objects when functions are missing, known broken, unsuitable for target-library builds, or known absent on specific hosts. Near the end of this chunk it rewrites entries such as `foo.o` or `foo.obj` into `${LIBOBJDIR}foo$U.$ac_objext` for `LIBOBJS` and `${LIBOBJDIR}foo$U.lo` for `LTLIBOBJS`.

`confdefs.h` is the accumulated C preprocessor state. The chunk appends macros such as `STDC_HEADERS`, `HAVE_*` headers/functions/declarations, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, type fallbacks (`intptr_t`, `uintptr_t`, `ssize_t`, `pid_t`), `WORDS_BIGENDIAN`, `HAVE_MMAP`, `HAVE_X86_SHA1_HW_SUPPORT`, `STACK_DIRECTION`, and platform-specific declarations.

## Dependencies

External shell dependencies include POSIX-ish `sh`, `sed`, `expr`, `tr`, `grep`, `egrep` or `grep -E`, `awk`, `sort`, `diff`, `rm`, `mv`, `cp`, `mkdir`, `chmod`, `hostname` or `uname`, and possibly `mktemp`. The script defensively probes many of these rather than assuming modern behavior.

Repository-local dependencies include `install-sh` or `install.sh` or `shtool`, `config.guess`, `config.sub`, `move-if-change`, `config.in`, `Makefile.in`, `testsuite/Makefile.in`, and optional host fragments under `libiberty/config/` such as `mh-aix`, `mh-cxux7`, `mh-fbsd21`, `mh-openedition`, and `mh-windows`.

Toolchain dependencies include a C compiler and preprocessor, `ar`, `ranlib`, optional `llvm-config`, optional LTO plugin files (`LLVMgold.so`, `liblto_plugin.so`, `liblto_plugin-0.dll`, `cyglto_plugin-0.dll`), optional `makeinfo`, and optional `perl`.

The feature probes compile, link, and sometimes run generated C programs. Runtime probes are skipped, guessed, or forced in cross-compilation or `gcc_no_link` situations. Several checks depend on platform headers such as `sys/types.h`, `sys/mman.h`, `sys/wait.h`, `vfork.h`, `x86intrin.h`, and `cpuid.h`.

## Libiberty-Specific Behavior

The replacement-function list starts with common libc compatibility functions such as `asprintf`, `basename`, `bcmp`, `bcopy`, `bzero`, `getpagesize`, `mem*`, `mkstemps`, `snprintf`, `str*`, `vasprintf`, `vsnprintf`, `waitpid`, and `setproctitle`. The separate `checkfuncs` list records optional host capabilities such as `canonicalize_file_name`, `dup3`, resource functions, spawn functions, `strerror`, `strsignal`, system-info APIs, and wait variants.

Target-library builds with `with_target_subdir` avoid relying on normal link tests for some platforms. For `with_newlib=yes`, MinGW, DJGPP, and VxWorks-like targets, the script uses hard-coded knowledge to decide which replacement objects to add and which `HAVE_*` macros to define. Native or non-special builds use `ac_fn_c_check_func` loops to link-test each function and append missing functions to `LIBOBJS`.

Special runtime or semantic checks include alloca stack direction, Cray alloca hooks, working `fork`, working `vfork`, `_doprnt` fallback for `v*printf`, external variables `sys_errlist`, `sys_nerr`, `sys_siglist`, AIX `_system_configuration.physmem`, working `mmap`, and working `strncmp` near page boundaries. Failed `vfork` and `strncmp` semantic checks add replacement objects even if the symbols exist.

Platform selection sets `pexecute` to `pex-win32`, `pex-djgpp`, `pex-msdos`, or `pex-unix`, which determines which process-execution implementation the Makefile should build.

## Risks And Edge Cases

The script is generated and highly portability-driven. Small edits can break old shells, cross builds, or unusual host triplets. The shell quoting is deliberately complex around command echoing, cache generation, `config.status` emission, and sed/awk script construction.

Cross-compilation is a major risk area. Runtime checks for endianness, `fork`, `vfork`, stack direction, CET behavior, `mmap`, and `strncmp` are guessed, disabled, or converted to defaults under cross compilation. Incorrect cache presets can therefore change generated `config.h` and replacement-object selection.

`gcc_no_link=yes` disables link tests and forces `cross_compiling=yes`. Helper functions explicitly error if link tests are attempted after this state, so any new checks must respect that boundary.

Hard-coded platform knowledge for Newlib, MinGW, DJGPP, VxWorks, UWIN, VMS, Android, HP-UX, Darwin, Solaris, AIX, Cygwin, and CET-capable Linux means behavior depends on exact `host`/`target` patterns. Updating triplet matching can change ABI or replacement-library behavior.

The LTO plugin probing executes `${AR} --plugin ... rc` on a temporary archive and conditionally sets `AR_PLUGIN_OPTION` and `RANLIB_PLUGIN_OPTION`. Misdetecting plugin support can affect LTO archive compatibility.

The generated `config.status` machinery builds awk and sed programs using unusual delimiters and line splitting at 148 characters. Variables with embedded newlines are scrubbed from the cache, but values with shell metacharacters still rely on careful generated quoting.

This chunk contains two non-ASCII no-break-space characters in comments around the Darwin `sbrk` note. They are comments only, but byte-for-byte generated-file expectations may matter if regenerating from Autoconf.

## Unresolved Cross-Chunk References

The chunk ends at line 9561 while writing the `CONFIG_FILE` processing section of `config.status`. The following logic is unresolved in the next line range:

- Completion of the `CONFIG_FILE` instantiation pipeline after `eval sed "$ac_sed_extra" "$ac_file_inputs" | ...`.
- The `CONFIG_HEADER` output path that applies `defines.awk` to `config.in`.
- The `CONFIG_COMMANDS` handling for the `default` command, likely including multilib or Makefile fragment post-processing.
- Final `config.status` execution, cleanup, error handling for `ac_write_fail`, final `chmod`/invocation behavior, and any concluding diagnostics.

The file-level merged report should connect this chunk's `ac_config_files="$ac_config_files Makefile testsuite/Makefile"` and `ac_config_headers="$ac_config_headers config.h:config.in"` state to the remaining `config.status` code after this chunk.


### chunk_58af1c413010_0002 lines 9562-9659

# Chunk Research: chunk_58af1c413010_0002

Source path: `sources/gcc/libiberty/configure`  
Line range: 9562-9659

## Overview

This chunk is the final section of the generated `configure` script. It closes out the generated `config.status` body, handles the last file-generation modes inside `config.status`, verifies that `config.status` was written successfully, optionally runs `config.status`, and emits a final warning for unrecognized configure options.

The code is mostly Autoconf-generated shell. Its behavior depends heavily on variables and helper functions emitted in earlier chunks, especially `as_fn_error`, `as_fn_exit`, `$CONFIG_STATUS`, `$CONFIG_FILES`, `$CONFIG_HEADERS`, `$ac_tmp`, `$ac_file`, `$ac_mode`, `$AWK`, `$SHELL`, and option-parsing state.

## APIs and Interfaces

- `as_fn_error STATUS MESSAGE LINENO EXIT_STATUS`: used to abort when output files, generated headers, or `config.status` cannot be created.
- `as_fn_exit STATUS`: used inside the generated `config.status` script and in the outer `configure` script when `config.status` fails.
- `$as_echo`: shell-safe echo helper used for diagnostics to file descriptors `5`, `6`, and `2`.
- `$AWK -f "$ac_tmp/defines.awk"`: generates `CONFIG_HEADER` output from `$ac_file_inputs`.
- `diff "$ac_file" "$ac_tmp/config.h"`: detects unchanged config headers to avoid rewriting them.
- `$SHELL $CONFIG_STATUS $ac_config_status_args`: invokes the generated `config.status` unless `--no-create` set `no_create=yes`.
- `. ${libiberty_topdir}/config-ml.in`: sources GCC/libiberty multilib configuration logic for target subdirectories.

## Control Flow

- Lines 9562-9580 finish the `CONFIG_FILE` path from the preceding chunk:
  - write substituted output to `$ac_tmp/out`;
  - warn if the output references `${datarootdir}` but does not define `datarootdir`;
  - remove `$ac_tmp/stdin`;
  - either print output for `ac_file=-` or replace the destination file with `$ac_tmp/out`;
  - abort through `as_fn_error` on creation failures.
- Lines 9581-9604 implement `:H`, the `CONFIG_HEADER` case:
  - for normal paths, write a generated header to `$ac_tmp/config.h`;
  - compare it with the existing target and log "unchanged" when identical;
  - otherwise replace the target header;
  - for `ac_file=-`, emit the generated header to stdout.
- Lines 9606-9608 implement `:C`, the `CONFIG_COMMANDS` case, which logs that command hooks for `$ac_file` are executing. The actual command-specific dispatch follows in the next `case`.
- Lines 9612-9623 contain the visible command hook for `"default":C`:
  - create/update `stamp-h` when `CONFIG_HEADERS` is nonempty;
  - when `CONFIG_FILES` is nonempty and `with_target_subdir` is set, force `ac_file=Makefile`, restore `LD` from `ORIGINAL_LD_FOR_MULTILIBS`, and source `config-ml.in`.
- Line 9624 closes the `for ac_tag` loop from earlier generated `config.status` logic.
- Lines 9627-9628 append `as_fn_exit 0` and terminate the here-document that writes `config.status`.
- Lines 9629-9632 restore `ac_clean_files` and fail if any previous append to `$CONFIG_STATUS` set `ac_write_fail`.
- Lines 9635-9654 optionally execute `config.status`:
  - skip execution if `no_create=yes`;
  - pass `--quiet` when `silent=yes`;
  - temporarily redirect file descriptor 5 to `/dev/null` so DOS-like systems can reopen `config.log`;
  - run `$SHELL $CONFIG_STATUS`;
  - reopen descriptor 5 on `config.log`;
  - exit with status 1 if `config.status` failed.
- Lines 9655-9658 emit a final warning for accumulated unrecognized options unless `enable_option_checking=no`.

## State and Data

- `$ac_tmp/out` holds substituted `CONFIG_FILE` output before final placement.
- `$ac_tmp/config.h` is the temporary generated header used to avoid unnecessary rewrites.
- `$ac_datarootdir_hack` and `$ac_datarootdir_seen` determine whether to scan generated output for an undefined `${datarootdir}` reference.
- `$ac_file`, `$ac_mode`, and `$ac_file_inputs` are per-tag state from the surrounding `for ac_tag` loop.
- `$CONFIG_HEADERS` controls whether `stamp-h` is touched for default config commands.
- `$CONFIG_FILES` and `$with_target_subdir` control whether multilib setup is sourced.
- `$ORIGINAL_LD_FOR_MULTILIBS` preserves the original linker setting before `config-ml.in` runs.
- `$ac_write_fail` records write failures while constructing `config.status`.
- `$no_create`, `$silent`, `$CONFIG_STATUS`, and `$ac_config_status_args` control the post-generation invocation of `config.status`.
- `$ac_unrecognized_opts` and `$enable_option_checking` preserve option parser results for the final warning.

## Dependencies

- Earlier generated Autoconf scaffolding must define helper functions, temporary directory cleanup, descriptor setup, and `config.status` here-document state.
- `sed`, `awk`, `diff`, `rm`, `mv`, `cat`, and the configured shell are required external tools.
- `config-ml.in` must exist under `${libiberty_topdir}` when configuring a target subdirectory with generated config files.
- The previous chunk supplies the beginning of the `CONFIG_FILE` generation pipeline and the open `case`/loop structure closed here.
- GCC/libiberty build conventions depend on `stamp-h` to signal header generation and on `config-ml.in` to generate multilib Makefile variants.

## Risks and Edge Cases

- Replacing generated files uses `rm -f "$ac_file" && mv "$ac_tmp/out" "$ac_file"`, so interruption between removal and move can leave the target missing.
- The datarootdir warning scans generated text with `sed`; unusual formatting or generated shell fragments may produce false positives or miss indirect references.
- Header replacement avoids rewrites only when `diff` succeeds; if `diff` is unavailable or errors for reasons other than content differences, the header is rewritten.
- The `config-ml.in` source is not guarded by an existence check in this chunk. A missing or invalid `${libiberty_topdir}/config-ml.in` will fail during `config.status`.
- `LD` is overwritten with `ORIGINAL_LD_FOR_MULTILIBS` immediately before sourcing `config-ml.in`, which can surprise later command hooks if they expect a modified `LD`.
- The descriptor-5 redirection assumes `config.log` can be reopened after `config.status`; failure to reopen is not explicitly checked here.
- Final unrecognized-option warnings may duplicate earlier warnings from option parsing, but fatal behavior is handled earlier and is not visible in this chunk.

## Unresolved Cross-Chunk References

- The opening of the `CONFIG_FILE` case and the pipeline feeding line 9562 are in the previous chunk.
- Definitions for `as_fn_error`, `as_fn_exit`, `$as_echo`, `$CONFIG_STATUS`, `$ac_tmp`, and file descriptor setup are outside this line range.
- Population of `$CONFIG_FILES`, `$CONFIG_HEADERS`, `$ac_file_inputs`, `$with_target_subdir`, and `${libiberty_topdir}` occurs earlier.
- The contents and side effects of `${libiberty_topdir}/config-ml.in` are external to this source slice.
- Option parser logic that fills `$ac_unrecognized_opts`, `$enable_option_checking`, `$no_create`, and `$silent` appears earlier in the same generated script.

