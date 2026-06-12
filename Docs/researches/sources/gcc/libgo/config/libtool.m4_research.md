# Research: sources/gcc/libgo/config/libtool.m4

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_263f3febce83_0001: lines 1-7352
- chunk_f44f3866b768_0002: lines 7353-7508

## Synthesized Findings

### chunk_263f3febce83_0001 lines 1-7352

# Chunk Research: chunk_263f3febce83_0001

Source path: `sources/gcc/libgo/config/libtool.m4`
Line range: 1-7352

## Scope Summary

This chunk contains almost all of GNU Libtool's Autoconf macro implementation for configuring libtool in `libgo`. It starts with licensing and version/prerequisite macros, defines `LT_INIT`, builds the m4 data structures used to emit a generated `libtool` script, probes compiler/linker/shell/tool behavior, encodes a large host-OS matrix for shared-library support, and defines language-tag configuration for C, C++, Fortran 77, Fortran, GCJ, Go, and Windows resource compilers.

The requested range stops at line 7352, immediately after the comment introducing `func_stripname` inside `_LT_PROG_XSI_SHELLFNS`; the function body and the fallback/non-XSI shell helper section continue outside this chunk.

## Public And Internal APIs

Primary user-facing Autoconf APIs in this chunk:

- `LT_PREREQ(VERSION)`: compares `LT_PACKAGE_VERSION` against a required version and fails via `m4_fatal` when too old.
- `LT_INIT([OPTIONS])`: main libtool initialization macro. It requires Autoconf 2.58, pulls in `ltoptions.m4`, `ltsugar.m4`, `ltversion.m4`, `ltobsolete.m4`, configures shell setup, parses libtool options, substitutes `LIBTOOL`, and delegates to `_LT_SETUP`.
- Compatibility aliases: `AC_PROG_LIBTOOL` and `AM_PROG_LIBTOOL` alias to `LT_INIT`; older `AC_LIBTOOL_*`, `LT_AC_PROG_*`, `AC_CHECK_LIBM`, `AC_PROG_LD`, `AM_PROG_LD`, `AC_PROG_NM`, and related names alias to newer macros.
- `LT_OUTPUT`: creates and runs `config.lt` for early libtool generation before `AC_OUTPUT`.
- `LT_SUPPORTED_TAG(TAG)` and `LT_LANG(LANG)`: expose and enable language-specific libtool configurations.
- `LT_CMD_MAX_LEN`: determines command-line length limits for the host/build OS.
- `LT_SYS_DLOPEN_SELF`: detects dynamic loading and whether a program can `dlopen` itself.
- `LT_PATH_LD`, `LT_PATH_NM`, `LT_LIB_M`, `LT_PROG_GCJ`, `LT_PROG_GO`, `LT_PROG_RC`: locate linkers, symbol tools, math libraries, and language toolchains.

Core internal m4 APIs and helpers:

- `_LT_CHECK_BUILDDIR`, `_LT_CC_BASENAME`, `_LT_FILEUTILS_DEFAULTS`, `_LT_SETUP`.
- `_LT_PREPARE_SED_QUOTE_VARS`, `_LT_PROG_LTMAIN`, `_LT_CONFIG_LIBTOOL_INIT`, `_LT_CONFIG_LIBTOOL`, `_LT_CONFIG_SAVE_COMMANDS`, `_LT_FORMAT_COMMENT`.
- `_LT_DECL`, `_LT_TAGDECL`, `_LT_TAGVAR`, `lt_decl_*` filtering/join helpers, and `_LT_LIBTOOL_DECLARE`/`_LT_LIBTOOL_CONFIG_VARS`/`_LT_LIBTOOL_TAG_VARS`, which form the declaration dictionary later emitted into generated `libtool`.
- `_LT_CONFIG_COMMANDS`, `_LT_GENERATED_FILE_INIT`, and `_LT_CONFIG(TAG)`, which assemble config-status actions and write the final `libtool` script by combining generated config variables with `ltmain.sh`.
- Probe helpers: `_LT_COMPILER_BOILERPLATE`, `_LT_LINKER_BOILERPLATE`, `_LT_COMPILER_OPTION`, `_LT_LINKER_OPTION`, `_LT_COMPILER_C_O`, `_LT_COMPILER_FILE_LOCKS`, `_LT_CHECK_OBJDIR`, `_LT_CMD_OLD_ARCHIVE`, `_LT_CMD_RELOAD`, `_LT_CMD_STRIPLIB`, `_LT_CMD_GLOBAL_SYMBOLS`.
- Platform/linker helpers: `_LT_REQUIRED_DARWIN_CHECKS`, `_LT_DARWIN_LINKER_FEATURES`, `_LT_SYS_MODULE_PATH_AIX`, `_LT_SYS_DYNAMIC_LINKER`, `_LT_CHECK_MAGIC_METHOD`, `_LT_PATH_MAGIC`, `_LT_PATH_TOOL_PREFIX`, `_LT_LINKER_HARDCODE_LIBPATH`, `_LT_LINKER_SHLIBS`.
- Language config helpers: `_LT_LANG_C_CONFIG`, `_LT_LANG_CXX_CONFIG`, `_LT_SYS_HIDDEN_LIBDEPS`, `_LT_LANG_F77_CONFIG`, `_LT_LANG_FC_CONFIG`, `_LT_LANG_GCJ_CONFIG`, `_LT_LANG_GO_CONFIG`, `_LT_LANG_RC_CONFIG`.
- Tool declaration helpers near the end of the range: `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, `_LT_DECL_SED`, fallback `AC_PROG_SED`, `_LT_CHECK_SHELL_FEATURES`, and the beginning of `_LT_PROG_XSI_SHELLFNS`.

## Control Flow

The main path begins at `LT_INIT`. It enforces macro ordering with `AC_BEFORE`, requires helper macro files and `ltmain.sh`, initializes shell state, parses `LT_INIT` options through `_LT_SET_OPTIONS` from external libtool option macros, sets `LIBTOOL_DEPS` and `LIBTOOL`, then calls `_LT_SETUP`.

`_LT_SETUP` is the central coordinator. It canonicalizes host/build, prepares sed quoting, locates echo, C compiler, linker, name lister, link and archive helpers, checks object directory naming, handles special AIX state, initializes defaults such as `ofile=libtool`, `can_build_shared=yes`, `libext=a`, compiler/linker variables, and then configures the default C tag through `LT_SUPPORTED_TAG([CC])`, `_LT_LANG_C_CONFIG`, `_LT_LANG_DEFAULT_CONFIG`, and `_LT_CONFIG_COMMANDS`.

Libtool output generation is staged. `_LT_CONFIG_LIBTOOL_INIT` and `_LT_CONFIG_LIBTOOL` accumulate shell fragments into m4 macros. `_LT_CONFIG_COMMANDS` either instructs `config.status` to run an already generated `config.lt` or emits the accumulated commands directly. `LT_OUTPUT` writes a standalone `config.lt`, appends the initialized variable declarations and command body, then executes it to produce the temporary/final `libtool` script.

`_LT_CONFIG(TAG)` writes the generated `libtool` script. For the default C tag, it writes a new `libtoolT` file with shebang, copyright, supported tags, untagged and tag-specific config variables, optional AIX `COLLECT_NAMES` handling, the top section of `ltmain.sh`, generated shell helper functions from `_LT_PROG_XSI_SHELLFNS`, the rest of `ltmain.sh`, then moves it to `libtool` and makes it executable. For non-default tags, it appends a tagged config block to the existing `libtool` file.

Language configuration follows a repeated pattern. Each `_LT_LANG_*_CONFIG` pushes or saves the relevant Autoconf language, sets `ac_ext`, `objext`, simple compile/link test snippets, maps the language compiler into `CC`/`compiler`, saves current state, runs compiler/linker/library probes in a strict order, registers tag variables, calls `_LT_CONFIG(TAG)`, and then restores saved state. C++ and Fortran-family tags additionally detect hidden compiler-supplied library dependencies via `_LT_SYS_HIDDEN_LIBDEPS`.

The platform decision flow is dominated by `case $host_os`, `case $host`, `case $host_cpu`, `case $host_vendor`, compiler basename checks, and GNU-vs-native linker checks. `_LT_SYS_DYNAMIC_LINKER` defines library naming, runtime path, install/uninstall, and system search path semantics. `_LT_LINKER_SHLIBS` decides whether shared libraries can be built and emits concrete `archive_cmds`, `archive_expsym_cmds`, hardcoding flags, whole-archive flags, module commands, and export-symbol commands.

## State And Data Flow

The file uses shell variables, Autoconf cache variables, and m4 dictionaries as shared state. There is little encapsulation; comments explicitly warn that probe order is significant.

Important configure-time shell state includes:

- Tool locations and commands: `SHELL`, `ECHO`, `SED`, `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `LD`, `NM`, `DUMPBIN`, `AR`, `STRIP`, `RANLIB`, `MAGIC_CMD`.
- Host/build state: `host`, `host_alias`, `host_os`, `host_cpu`, `host_vendor`, `build`, `build_alias`, `build_os`.
- Compiler state: `CC`, `CXX`, `F77`, `FC`, `GCJ`, `GOC`, `RC`, `GCC`, `GXX`, `G77`, `LTCC`, `LTCFLAGS`, `compiler`, `cc_basename`, `ac_ext`, `objext`.
- Libtool output state: `ofile`, `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `CONFIG_LT`, `cfgfile`, `available_tags`.
- Build policy state: `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `can_build_shared`, `need_locks`, `need_lib_prefix`, `need_version`.
- Linker/library state: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `old_archive_cmds`, `reload_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `library_names_spec`, `soname_spec`, `shrext_cmds`.
- Tag-specific variants produced with `_LT_TAGVAR`, for example `archive_cmds_CXX`, `lt_prog_compiler_pic_F77`, or `compiler_GO`.

Autoconf cache variables capture expensive or host-sensitive probe results, including `lt_cv_sys_max_cmd_len`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `lt_cv_deplibs_check_method`, `lt_cv_path_NM`, `lt_cv_nm_interface`, `lt_cv_sys_global_symbol_pipe`, `lt_cv_prog_compiler_*`, `lt_cv_dlopen*`, Darwin linker feature checks, and sed path checks.

The `_LT_DECL` m4 dictionary is central. Macros register each variable's libtool-visible name, quoting mode, description, and whether it is tag-specific. Later code enumerates this dictionary to quote shell values safely for `config.status` and to emit documented assignments into the generated `libtool` script.

## Dependencies

Autoconf/m4 dependencies visible in this chunk:

- Autoconf macros such as `AC_DEFUN`, `AC_REQUIRE`, `AC_PREREQ`, `AC_BEFORE`, `AC_CACHE_CHECK`, `AC_CACHE_VAL`, `AC_CHECK_TOOL`, `AC_CHECK_TOOLS`, `AC_CHECK_LIB`, `AC_CHECK_FUNC`, `AC_CHECK_HEADERS`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_SAVE`, `AC_LANG_RESTORE`, `AC_LINK_IFELSE`, `AC_LANG_PROGRAM`, `AC_LANG_SOURCE`, `AC_SUBST`, `AC_DEFINE_UNQUOTED`, `AC_MSG_*`, and `AU_ALIAS`/`AU_DEFUN`.
- Libtool support macros expected from companion m4 files: `_LT_SET_OPTIONS`, `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION`, plus ltsugar helpers such as `lt_if_append_uniq`, `lt_dict_add_subkey`, `lt_dict_fetch`, `lt_dict_filter`, `lt_join`, and `lt_combine`.
- Autoconf shell internals and compatibility helpers such as `AS_MESSAGE_LOG_FD`, `AS_MESSAGE_FD`, `AS_EXIT`, `AS_BOX`, `AS_PREPARE`, `AS_SHELL_SANITIZE`, `AS_INIT_GENERATED`, `$as_me`, `$as_unset`, `$as_executable_p`, and `$ac_executable_extensions`.

External tool dependencies:

- Core POSIX-ish tools: `sed`, `awk`, `grep`/`egrep`/`fgrep`, `sort`, `uniq`, `diff`, `cmp`, `expr`, `tr`, `mkdir`, `rm`, `mv`, `cp`, `chmod`, `ln`, `touch`, `cat`, `printf` or shell `print`.
- Compiler/linker tools: C/C++/Fortran/GCJ/Go/RC compilers, `ld`, `nm`, `dumpbin`, `objdump`, `ar`, `ranlib`, `strip`, `file`, platform-specific linkers and options.
- Platform tools: Darwin `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`; AIX `dump`; BSD `sysctl`; platform `ldconfig`; Solaris `/usr/xpg4/bin/sed` fallback.
- Generated-file dependency: `ltmain.sh`, located through `ac_aux_dir`, is spliced into the emitted `libtool` script.

## Platform Behavior

The chunk hard-codes a broad portability matrix. It includes special behavior for AIX, AmigaOS, BeOS, BSD variants, Cygwin, MinGW, CEgcc, Darwin/Rhapsody, DG/UX, Haiku, HP-UX, Interix, IRIX, GNU/Hurd, Linux, kFreeBSD GNU, Kopensolaris GNU, NetBSD, NewOS, QNX/Neutrino, OpenBSD, OS/2, OSF/Tru64, RDOS, Solaris, SunOS, SCO/OpenUNIX/UnixWare/SysV, TPF, UTS, VxWorks, MS-DOS/DJGPP, and others.

The most important platform outputs are:

- Whether shared libraries are supported at all (`ld_shlibs`, `can_build_shared`).
- Shared object suffix and naming (`shrext_cmds`, `library_names_spec`, `soname_spec`, `version_type`).
- Runtime search behavior (`shlibpath_var`, `runpath_var`, `shlibpath_overrides_runpath`, `hardcode_*`, `inherit_rpath`).
- Link commands (`archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `whole_archive_flag_spec`).
- Export-symbol processing for Unix `nm`, MS `dumpbin`, Windows import libraries, Darwin exported-symbol lists, GNU ld version scripts, and Solaris map files.

## Risks And Maintenance Concerns

- This file is generated/vendor-style libtool m4. Local edits are risky because downstream regeneration from Libtool could overwrite changes, and small quoting changes can break many hosts.
- Macro ordering matters. Several sections explicitly state that probe order should not be changed because later macros depend on variables set by earlier probes.
- Quoting is highly fragile. m4 quoting, shell quoting, sed substitutions, delayed variable expansion, command fragments stored in variables, and generated `config.status` scripts all interact.
- Host matching is broad and old. New or renamed OS/compiler triples may silently fall into generic branches, disabling shared libraries or selecting wrong flags.
- Compiler probes execute generated test programs or link commands. Cross-compiling paths intentionally degrade to cached/unknown states in some places, especially `dlopen` self-tests.
- Many probes rely on parsing human-oriented tool output from `ld --help`, `ld -v`, `nm`, `file`, compiler verbose output, `dump`, and `sysctl`; these formats are not stable APIs.
- Several commands use temporary files named `conftest*`, `libconftest*`, `.libs`, `a.out`, etc. Interrupted or parallel configure execution in the same directory would be hazardous, although Autoconf normally serializes these probes.
- Some branches intentionally disable shared-library support for old or unreliable toolchains. Updating those decisions requires platform testing, not just syntax review.
- The C++ hidden-dependency extraction is heuristic and can misclassify compiler runtime objects or libraries, especially when verbose compiler output changes.
- Windows/Cygwin/MinGW DLL logic depends on generated `.def` files, import archives, `func_win32_libid` from `ltmain.sh`, and `PATH` search behavior; failure modes can appear only at install or runtime.
- Darwin and AIX handling is deeply coupled to platform linker semantics and auxiliary tools; stale assumptions affect install names, exported symbol files, runtime paths, and debug-symbol handling.

## Unresolved Cross-Chunk References

- `_LT_PROG_XSI_SHELLFNS` begins in this chunk at line 7309, but this range ends at line 7352 before `func_stripname` is implemented and before the macro closes. Later lines must be read to understand all generated shell helper functions inserted into `libtool`.
- The generated shell functions are inserted between two `ltmain.sh` slices in `_LT_CONFIG`; behavior after line 7352 affects the final generated script but is outside this report.
- `_LT_SET_OPTIONS`, option variables such as `enable_shared`/`enable_static` defaults, and macros declared in `ltoptions.m4`, `ltsugar.m4`, `ltversion.m4`, and `ltobsolete.m4` are required but not defined in this chunk.
- `LT_PACKAGE_VERSION` is read by `LT_PREREQ` but defined outside this chunk, likely in companion libtool version macros.
- `ltmain.sh` supplies runtime shell functions referenced here, including `func_win32_libid`, `func_echo_all` interactions in generated commands, and the main libtool implementation that consumes the config variables emitted by this file.
- Some Autoconf internals and compatibility macros (`AS_INIT_GENERATED`, `_AS_DETECT_SUGGESTED`, `AS_*`, `$as_*`) are assumed to exist based on the Autoconf version and are not defined here.
- The file has 7508 lines; lines 7353-7508 are outside the requested chunk and likely finish `_LT_PROG_XSI_SHELLFNS` plus non-XSI fallback helpers. Those lines are needed for a complete per-file report.

## Chunk-Level Interpretation

Within this line range, `libtool.m4` is best understood as a code generator and probe orchestrator rather than runtime application code. It computes a portable configuration model for libtool by combining Autoconf cache checks, compiler/linker feature tests, host-specific policy tables, and m4-managed declarations, then emits shell script fragments that become the project-local `libtool`.

For `libgo`, the notable local relevance is the presence of `_LT_LANG_GO_CONFIG` and `LT_PROG_GO`, which configure the GNU Go compiler tag using `GOC`/`gccgo`, `go` source extension tests, GNU-compiler assumptions, and the same PIC/linker/shared-library machinery used by C-family tags.


### chunk_f44f3866b768_0002 lines 7353-7508

# Chunk Research: chunk_f44f3866b768_0002

Source path: `sources/gcc/libgo/config/libtool.m4`
Line range: 7353-7508

## Scope

This chunk is inside the `_LT_PROG_XSI_SHELLFNS` M4 macro. The macro emits shell helper functions into the generated libtool configuration file via `cat << \_LT_EOF >> "$cfgfile"`. The slice begins in the XSI-shell branch, closes that here-document, emits the Bourne-compatible fallback branch, then emits a separate `func_append` implementation selected by `$lt_shell_append`.

## APIs and Generated Functions

- `func_stripname prefix suffix name`: strips a known prefix and suffix from `name`, writing the result to global shell variable `func_stripname_result`.
- `func_opt_split option`: splits an option of the form `--name=value`, writing `func_opt_split_opt` and `func_opt_split_arg`.
- `func_lo2o object`: converts a `.lo` libtool object name to an ordinary object name using `${objext}` or the `$lo2o` sed script, writing `func_lo2o_result`.
- `func_xform libobj-or-source`: converts an input path by replacing/removing its extension with `.lo`, writing `func_xform_result`.
- `func_arith arithmetic-term...`: evaluates shell arithmetic into `func_arith_result`.
- `func_len string`: returns string length in `func_len_result`.
- Bourne fallback only: `func_dirname file append nondir_replacement` and `func_basename file`, both using `$SED` scripts and writing `func_dirname_result` / `func_basename_result`.
- `func_append var value`: appends a value to the named shell variable. It is emitted after the XSI/Bourne helper choice, with one version for shells supporting `+=` assignment and one portable fallback using variable expansion through `eval`.

These are generated shell APIs, not M4 APIs. They communicate almost entirely through conventional global result variables rather than stdout or return codes.

## Control Flow

Lines 7353-7401 complete the `case $xsi_shell in yes)` branch that started before this chunk. This XSI branch uses shell parameter expansion for prefix/suffix stripping, option splitting, `.lo` conversion, extension replacement, arithmetic, and string length.

Lines 7402-7481 define the default `*)` branch for non-XSI or less capable Bourne-compatible shells. The fallback branch writes analogous helper functions, but implements them with `$ECHO`, `$SED`, and `expr` instead of `${parameter#pattern}`, `${#var}`, or `$((...))`. It also emits `func_dirname` and `func_basename`; `func_dirname_and_basename` is intentionally omitted because a portable version is expected from `general.m4sh`.

Lines 7483-7507 run a second, independent `case $lt_shell_append in ...)` after the XSI/Bourne helper selection. If `$lt_shell_append` is `yes`, the generated `func_append` uses `eval "$[1]+=\$[2]"`. Otherwise it emits a fallback equivalent: `eval "$[1]=\$$[1]\$[2]"`.

The chunk ends by closing the M4 macro body with `])`.

## State and Data Dependencies

- `$cfgfile` is the output file being appended with generated shell code.
- `$xsi_shell` selects the optimized XSI implementation versus the Bourne fallback implementation. Its detection occurs outside this chunk.
- `$lt_shell_append` selects whether generated shell code can rely on `var+=value`.
- `$objext` supplies the platform object extension for `.lo` to object conversion in the XSI branch.
- `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, and `$max_cmd_len` are configured outside this chunk and consumed by fallback implementations.
- Result state is held in global variables such as `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, `func_len_result`, `func_dirname_result`, and `func_basename_result`.
- M4 quoting uses `$[1]`, `$[@]`, and `$[*]` so generated shell references survive M4 expansion.

## Dependencies and Interactions

The generated functions are common libtool-script utility routines. Later generated libtool code is expected to call them by name and read their corresponding result variables. The fallback branch depends on sed scripts established elsewhere, particularly `$dirname`, `$basename`, and `$lo2o`, while the XSI branch depends on shell support for parameter expansion, arithmetic expansion, and `${#var}`.

The comment at lines 7426-7428 creates a cross-file dependency on `general.m4sh`: this chunk assumes that a portable `func_dirname_and_basename` has already been provided there for shells that take the fallback branch. The XSI branch defines its own version before this chunk.

## Risks and Edge Cases

- `func_stripname` assumes prefix and suffix values contain no globbing or regex-sensitive characters, except a leading dot in the suffix. Violating that contract can produce incorrect stripping, especially in the sed fallback.
- The fallback `func_opt_split` sed scripts appear tailored to long options containing `=`. Inputs without `=` may yield surprising `func_opt_split_arg` values.
- The XSI `func_arith` uses shell arithmetic expansion; invalid or shell-specific arithmetic expressions can fail differently from the fallback `expr` implementation.
- `func_len` fallback warns that the string may not start with a hyphen because it is passed to `expr`; on expression failure it returns `$max_cmd_len`, which is a conservative fallback rather than the true length.
- Both `func_append` variants use `eval` with a variable name supplied as an argument. Callers must pass trusted variable names, or this would become code injection in the generated shell script.
- The fallback implementations rely on `$ECHO | $SED`, so unusual filenames containing newlines or values interpreted by nonportable `echo` implementations may behave differently from the XSI branch.

## Unresolved Cross-Chunk References

- The start of `_LT_PROG_XSI_SHELLFNS`, the setup of `$xsi_shell`, and earlier XSI helper definitions are outside this chunk.
- Detection and declaration of `$lt_shell_append` occur before this range.
- Definitions of `$cfgfile`, `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len` are outside this chunk.
- Consumers of the emitted helper functions are outside this range, so exact call sites and assumptions about result variables require other chunks.
- The portable `func_dirname_and_basename` referenced from `general.m4sh` is not visible here.

