# Research: sources/gcc/libtool.m4

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_317c9af25d5b_0001: lines 1-7301
- chunk_872c7f2ca86b_0002: lines 7302-7561

## Synthesized Findings

### chunk_317c9af25d5b_0001 lines 1-7301

# Chunk Research: chunk_317c9af25d5b_0001

Source: `sources/gcc/libtool.m4`
Line range: 1-7301

## Scope

This chunk contains nearly all of GCC's vendored GNU Libtool Autoconf macro body. It starts at the file header and copyright, defines the primary `LT_INIT` entry point, builds the macro machinery for generating the `libtool` script, discovers platform tools and linker capabilities, configures language tags for C, C++, Fortran 77, Fortran, GCJ, and Windows resources, and ends at the completion of a fallback `AC_PROG_SED` implementation. The file continues after this chunk with legacy aliases and shell helper generation, so this report treats line 7301 as a cut point, not the end of the source file.

## APIs and Macro Surface

Public or externally used Autoconf macros in this chunk:

- `LT_PREREQ(VERSION)` verifies `LT_PACKAGE_VERSION` against a required version and fails through `m4_fatal` when too old.
- `LT_INIT([OPTIONS])` is the main libtool setup entry point. It requires Autoconf 2.58, pulls in auxiliary libtool option/version macros, records `LIBTOOL_DEPS`, sets `LIBTOOL`, parses options through `_LT_SET_OPTIONS`, and invokes `_LT_SETUP`.
- Compatibility aliases map old public names to current names: `AC_PROG_LIBTOOL`, `AM_PROG_LIBTOOL`, `AC_LIBTOOL_CXX`, `AC_LIBTOOL_F77`, `AC_LIBTOOL_FC`, `AC_LIBTOOL_GCJ`, `AC_LIBTOOL_RC`, `AC_LIBTOOL_COMPILER_OPTION`, `AC_LIBTOOL_LINKER_OPTION`, `AC_LIBTOOL_SYS_MAX_CMD_LEN`, `AC_LIBTOOL_DLOPEN_SELF`, `AM_PROG_LD`, `AC_PROG_LD`, `AM_PROG_NM`, `AC_PROG_NM`, and `AC_CHECK_LIBM`.
- `LT_OUTPUT` generates a temporary `config.lt` script for early libtool creation before `AC_OUTPUT`, then executes it.
- `LT_SUPPORTED_TAG(TAG)` is a traceable marker macro for supported `--tag` values.
- `LT_LANG(LANG)` enables a language-specific libtool tag: C, C++, Java/GCJ, Fortran 77, Fortran, or Windows Resource.
- `_LT_COMPILER_OPTION(...)` and `_LT_LINKER_OPTION(...)` are cache-backed feature probes for compiler and linker flags.
- `LT_CMD_MAX_LEN` computes and declares maximum command-line length.
- `LT_SYS_DLOPEN_SELF` determines dynamic loading support and whether an executable can `dlopen` itself.
- `LT_PATH_LD` finds the linker and determines whether it is GNU ld.
- `LT_PATH_NM` finds a BSD-compatible `nm` or MS `dumpbin`.
- `LT_LIB_M` probes the math library.
- `LT_PROG_GCJ` and `LT_PROG_RC` discover `gcj` and `windres`.

Major private macros and helpers:

- Initialization and declaration machinery: `_LT_CHECK_BUILDDIR`, `_LT_CC_BASENAME`, `_LT_FILEUTILS_DEFAULTS`, `_LT_SETUP`, `_LT_PREPARE_SED_QUOTE_VARS`, `_LT_PROG_LTMAIN`, `_LT_CONFIG_LIBTOOL_INIT`, `_LT_CONFIG_LIBTOOL`, `_LT_CONFIG_SAVE_COMMANDS`, `_LT_FORMAT_COMMENT`, `_LT_DECL`, `_LT_TAGDECL`, `_LT_TAGVAR`, `_LT_CONFIG_STATUS_DECLARE`, `_LT_CONFIG_STATUS_DECLARATIONS`, `_LT_LIBTOOL_TAGS`, `_LT_LIBTOOL_DECLARE`, `_LT_LIBTOOL_CONFIG_VARS`, `_LT_LIBTOOL_TAG_VARS`, `_LT_CONFIG_COMMANDS`, `_LT_GENERATED_FILE_INIT`, and `_LT_CONFIG`.
- Language configuration: `_LT_LANG`, `_LT_LANG_DEFAULT_CONFIG`, `_LT_TAG_COMPILER`, `_LT_LANG_C_CONFIG`, `_LT_LANG_CXX_CONFIG`, `_LT_LANG_F77_CONFIG`, `_LT_LANG_FC_CONFIG`, `_LT_LANG_GCJ_CONFIG`, and `_LT_LANG_RC_CONFIG`.
- Platform/tool probes: `_LT_COMPILER_BOILERPLATE`, `_LT_LINKER_BOILERPLATE`, `_LT_REQUIRED_DARWIN_CHECKS`, `_LT_DARWIN_LINKER_FEATURES`, `_LT_SYS_MODULE_PATH_AIX`, `_LT_SHELL_INIT`, `_LT_PROG_ECHO_BACKSLASH`, `_LT_ENABLE_LOCK`, `_LT_CMD_OLD_ARCHIVE`, `_LT_HEADER_DLFCN`, `_LT_TRY_DLOPEN_SELF`, `_LT_COMPILER_C_O`, `_LT_COMPILER_FILE_LOCKS`, `_LT_CHECK_OBJDIR`, `_LT_LINKER_HARDCODE_LIBPATH`, `_LT_CMD_STRIPLIB`, `_LT_SYS_DYNAMIC_LINKER`, `_LT_PATH_TOOL_PREFIX`, `_LT_PATH_MAGIC`, `_LT_PATH_LD_GNU`, `_LT_CMD_RELOAD`, `_LT_CHECK_MAGIC_METHOD`, `_LT_COMPILER_NO_RTTI`, `_LT_CMD_GLOBAL_SYMBOLS`, `_LT_COMPILER_PIC`, `_LT_LINKER_SHLIBS`, `_LT_SYS_HIDDEN_LIBDEPS`, `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, `_LT_DECL_SED`, and fallback `AC_PROG_SED`.

## Control Flow

The main configure-time path is `LT_INIT` to `_LT_SETUP`. `LT_INIT` first enforces ordering with `LT_LANG`, `LT_OUTPUT`, and `LTDL_INIT`; prevents unexpanded `LT_` macros; requires companion libtool macro files; initializes the shell; parses libtool options; sets `LIBTOOL` and `LIBTOOL_DEPS`; then delegates all probing to `_LT_SETUP`.

`_LT_SETUP` establishes host/build metadata, compiler/linker/nm tools, filesystem defaults, shell behavior, reload commands, dependent-library recognition, static archive commands, and global symbol parsing. It initializes config output accumulation, checks the object directory, declares compiler tag variables, applies AIX-specific `COLLECT_NAMES`, sets shared/static defaults, discovers `file` when needed, then configures the default C tag through `_LT_LANG_C_CONFIG`, registers additional language hooks through `_LT_LANG_DEFAULT_CONFIG`, and finally emits accumulated `AC_CONFIG_COMMANDS` through `_LT_CONFIG_COMMANDS`.

Libtool script generation is accumulated rather than emitted immediately. `_LT_CONFIG_LIBTOOL_INIT` and `_LT_CONFIG_LIBTOOL` append init and body fragments into m4 macros. `_LT_CONFIG_COMMANDS` decides whether `config.status` should run `config.lt` from `LT_OUTPUT` or inline the accumulated commands. `_LT_CONFIG` writes the base `libtool` script for the default C tag, inserts copied config variables, splices generated shell functions from `ltmain.sh`, and appends tagged language config blocks for non-C tags.

Language-tag control flow is deliberately ordered. C calls `_LT_COMPILER_NO_RTTI`, `_LT_COMPILER_PIC`, `_LT_COMPILER_C_O`, `_LT_COMPILER_FILE_LOCKS`, `_LT_LINKER_SHLIBS`, `_LT_SYS_DYNAMIC_LINKER`, `_LT_LINKER_HARDCODE_LIBPATH`, `_LT_CMD_STRIPLIB`, and `_LT_CONFIG`. C++ first sets default tag state and may use cached C++ linker state, then runs shared-library linker logic with extensive C++-specific branches; it also calls `_LT_SYS_HIDDEN_LIBDEPS` to infer compiler runtime dependencies. Fortran 77 and Fortran preserve and replace `CC`/`GCC` with the relevant compiler, run the same PIC/linker/dynamic-linker/hardcode sequence, then restore C state. GCJ similarly swaps in `GCJ`, assumes GCC semantics, and configures PIC/linker behavior. RC is minimal: it sets the resource compiler tag, marks `-c -o` support as yes, and emits tag config.

Most platform logic is expressed as nested `case $host_os`, `case $host_cpu`, `case $host`, and compiler basename checks. The largest matrices are `_LT_SYS_DYNAMIC_LINKER`, `_LT_COMPILER_PIC`, and `_LT_LINKER_SHLIBS`; they encode OS-specific library naming, runtime path variables, shared-link commands, PIC flags, export-symbol handling, and hardcode behavior.

## State and Data Flow

Persistent libtool configuration state is recorded through `_LT_DECL` and `_LT_TAGDECL`. These macros populate `lt_decl_dict` and `lt_decl_varnames`; later `_LT_LIBTOOL_CONFIG_VARS` and `_LT_LIBTOOL_TAG_VARS` render the declarations into the generated `libtool` script. Values are marked as unquoted, shell-quoted, or double-quoted with value codes `0`, `1`, and `2`.

Important global variables initialized or derived in this chunk include `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `ofile`, `can_build_shared`, `libext`, `with_gnu_ld`, `old_CC`, `old_CFLAGS`, `LTCC`, `LTCFLAGS`, `LD`, `MAGIC_CMD`, `deplibs_check_method`, `file_magic_cmd`, `objdir`, `need_locks`, `max_cmd_len`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, `old_archive_cmds`, `reload_flag`, `reload_cmds`, `global_symbol_pipe`, `global_symbol_to_cdecl`, `variables_saved_for_relink`, and sed/echo quoting helpers.

Important tag-scoped variables are produced through `_LT_TAGVAR`, including `compiler`, `GCC`, `LD`, `objext`, `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_cv_prog_compiler_c_o`, `ld_shlibs`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_*`, `export_dynamic_flag_spec`, `whole_archive_flag_spec`, `compiler_needs_object`, `archive_cmds_need_lc`, `predep_objects`, `postdep_objects`, `predeps`, `postdeps`, `compiler_lib_search_path`, and `compiler_lib_search_dirs`.

Cache variables are used heavily to avoid repeated probes: examples include `lt_cv_sys_max_cmd_len`, `lt_cv_apple_cc_single_mod`, `lt_cv_ld_exported_symbols_list`, `lt_cv_ld_force_load`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `lt_cv_ld_reload_flag`, `lt_cv_deplibs_check_method`, `lt_cv_path_NM`, `lt_cv_nm_interface`, `lt_cv_sys_global_symbol_pipe`, tag-specific compiler/linker option caches, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`, and `lt_cv_path_SED`.

State mutation is intentionally global and order-sensitive. The file comments explicitly warn that language config macro order should not be changed because macros share shell variables such as `CC`, `GCC`, `compiler`, `LD`, `enable_shared`, `enable_static`, `can_build_shared`, `archive_cmds`, and platform flags.

## Dependencies

Autoconf/m4 dependencies include `AC_PREREQ`, `AC_REQUIRE`, `AC_BEFORE`, `AC_PROVIDE_IFELSE`, `AC_DEFUN`, `AU_ALIAS`, `AU_DEFUN`, `m4_require`, `m4_defun`, `m4_defun_once`, `m4_define`, `m4_ifdef`, `m4_ifndef`, `m4_append`, `m4_pattern_forbid`, `m4_pattern_allow`, `AC_CONFIG_COMMANDS`, `AC_CONFIG_AUX_DIR_DEFAULT`, `AC_CANONICAL_HOST`, `AC_CANONICAL_BUILD`, `AC_PROG_CC`, `AC_PROG_LN_S`, `AC_PROG_AWK`, `AC_CHECK_TOOL`, `AC_CHECK_TOOLS`, `AC_CHECK_FUNC`, `AC_CHECK_LIB`, `AC_CHECK_HEADERS`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_CACHE_CHECK`, `AC_CACHE_VAL`, `AC_LINK_IFELSE`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_SAVE`, `AC_LANG_RESTORE`, `AC_SUBST`, and `AC_DEFINE_UNQUOTED`.

Libtool companion macros expected from other files include `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION`, `LT_PACKAGE_VERSION`, `_LT_SET_OPTIONS`, and the `lt_*` m4 dictionary/list helpers such as `lt_if_append_uniq`, `lt_dict_add_subkey`, `lt_dict_fetch`, `lt_dict_filter`, `lt_join`, and `lt_combine`.

Generated script dependencies include `ltmain.sh` and its shell functions. `_LT_CONFIG` splices `ltmain.sh` around the marker `# Generated shell functions inserted here`, then inserts `_LT_PROG_XSI_SHELLFNS`, which is defined after this chunk and therefore is a cross-chunk dependency.

External tools detected or used include shell, `sed`, `grep`/`egrep`/`fgrep`, `awk`, `ld`, `nm`, `dumpbin`, `objdump`, `file`, `ar`, `strip`, `ranlib`, `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`, `gcc`/compiler drivers, `dump` on AIX, `sysctl`, `getconf`, `expr`, `sort`, `uniq`, `cmp`, `diff`, `strings`, and platform-specific tools such as `a2ixlibrary`, `emxexp`, and `cygpath`.

This GCC-local copy also calls `CLANG_PLUGIN_FILE(plugin_file)` and `GCC_PLUGIN_OPTION(plugin_option)` inside `_LT_CMD_OLD_ARCHIVE` before adding plugin options to `AR` and `RANLIB`. Those macros are not defined in this chunk and must come from GCC's surrounding Autoconf macro environment.

## Platform and Linker Matrices

`_LT_SYS_DYNAMIC_LINKER` sets the dynamic linker model, library naming, soname, shared extension, install/uninstall commands, runtime search variables, and system library search paths for AIX, AmigaOS, BeOS, BSD variants, Cygwin/MinGW/pw32/cegcc, Darwin/Rhapsody, DG/UX, Haiku, HP-UX, Interix, IRIX/NonStop-UX, Linux/GNU/kBSD/kOpenSolaris/uClinux FDPIC, NetBSD, QNX, OpenBSD, OS/2, OSF, RDOS, Solaris, SunOS, SysV variants, TPF, UTS, and VxWorks 7. It disables shared builds by setting `can_build_shared=no` when no dynamic linker is known.

`_LT_COMPILER_PIC` determines wrapper linker flag syntax, PIC flags, and static-link flags. It has separate paths for C++ with `GXX`, C++ without `GXX`, CUDA `nvcc`, and the generic C/Fortran/GCJ path. Common outputs are `${wl}` syntax, `-fPIC`, `-fpic`, `-KPIC`, `+Z`, `-qpic`, `-DDLL_EXPORT`, `-fno-common`, `-shared`, and platform-specific static flags. It then validates PIC and static flags using `_LT_COMPILER_OPTION` and `_LT_LINKER_OPTION`.

`_LT_LINKER_SHLIBS` determines whether shared libraries can be built and how. It initializes conservative defaults, chooses GNU ld or native linker logic, sets export-symbol commands, and fills `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, hardcode flags, `whole_archive_flag_spec`, and related tag declarations. It includes special handling for GNU ld ELF support and anonymous version scripts, AIX native linking and runtime linking, Darwin via `_LT_DARWIN_LINKER_FEATURES`, Windows import libraries and `.def` files, HP-UX `+h`/`+b`, IRIX/OSF `-set_version` and registry options, Solaris map files, OS/2 `.def` generation, and many legacy SysV cases. It also probes whether `-lc` is needed in shared-library link commands.

`_LT_SYS_HIDDEN_LIBDEPS` parses verbose compiler link output to find implicit compiler runtime dependencies. It compiles language-specific test sources, walks the output from `output_verbose_link_cmd`, separates pre-object and post-object dependencies, records `-L`, `-R`, `-l`, and object arguments, and applies overrides for broken Interix and Sun C++/Solaris STL cases.

## Risks and Fragile Areas

- The macro set relies on global shell variables and deliberate sequencing. Reordering the language config probe chain can corrupt shared variables such as `CC`, `GCC`, `LD`, `enable_shared`, `archive_cmds`, and `can_build_shared`.
- Quoting is complex. `_LT_PREPARE_SED_QUOTE_VARS`, `_LT_CONFIG_STATUS_DECLARATIONS`, and `_LT_OUTPUT_LIBTOOL_COMMANDS_INIT` perform single-quote, double-quote, variable-delay, and glob escaping for values that are later evaluated by `config.status` and the generated `libtool` script.
- Many platform cases encode historical compiler/linker behavior. Seemingly obsolete branches still affect cross-compilation or old host support, and changes can break toolchains that cannot be tested on a modern host.
- Generated command strings use `~` separators and nested shell substitutions. Incorrect escaping in `archive_cmds`, `archive_expsym_cmds`, `postinstall_cmds`, or hardcode flags can produce broken generated scripts rather than immediate configure-time failures.
- Several probes execute compiled test programs or inspect produced binaries. Cross-compiling paths degrade to conservative or `unknown` values, especially for dlopen-self and dynamic linker behavior.
- Windows, Darwin, AIX, HP-UX, Solaris, and C++ compiler branches have dense special cases. Risk is high around import libraries, `@rpath`, AIX libpath, HP-UX library path hardcoding, Solaris map/version scripts, and C++ implicit runtime dependency parsing.
- `_LT_CMD_OLD_ARCHIVE` in this GCC copy mutates `AR` and `RANLIB` with compiler plugin options. This depends on GCC-specific plugin macros and on tool `--help` output containing `--plugin`; failures could silently omit LTO/plugin support for archives.
- `_LT_LINKER_SHLIBS` can set `can_build_shared=no` after earlier defaults suggested shared support. Later language tags inherit this global shared-build decision.
- The fallback `AC_PROG_SED` writes growing temporary files while probing truncation behavior. It is bounded but still filesystem and PATH dependent.

## Unresolved Cross-Chunk References

- The chunk ends at line 7301 immediately after the fallback `AC_PROG_SED` definition. The old `LT_AC_PROG_SED` alias and the `_LT_CHECK_SHELL_FEATURES` and `_LT_PROG_XSI_SHELLFNS` definitions begin after this range, but both are referenced earlier in this chunk.
- `_LT_PROG_XSI_SHELLFNS` is required by `_LT_CONFIG` when generating the final libtool script, but its shell function body is outside this chunk.
- `_LT_CHECK_SHELL_FEATURES` is required by `_LT_SETUP` and `_LT_SYS_DYNAMIC_LINKER`, but its implementation is outside this chunk.
- `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION`, `_LT_SET_OPTIONS`, `LT_PACKAGE_VERSION`, and the `lt_dict_*`/`lt_*` m4 helper macros are referenced but not defined here.
- `CLANG_PLUGIN_FILE` and `GCC_PLUGIN_OPTION` are referenced by `_LT_CMD_OLD_ARCHIVE` and must be supplied by GCC's broader configure macro set.
- `ltmain.sh` contents, especially the `# Generated shell functions inserted here` marker and shell functions such as `func_win32_libid`, are external to this m4 file but required by generated libtool behavior.


### chunk_872c7f2ca86b_0002 lines 7302-7561

# Chunk Research: chunk_872c7f2ca86b_0002

Source path: `sources/gcc/libtool.m4`  
Line range: 7302-7561

## Scope

This chunk closes a preceding `m4_ifndef`, preserves the old `LT_AC_PROG_SED` name as an Autoconf alias for `AC_PROG_SED`, and defines two libtool-internal M4 macros:

- `_LT_CHECK_SHELL_FEATURES`: probes the configure-time shell for XSI parameter expansion, arithmetic expansion, `${#var}` length support, `+=` assignment support, `unset`, and ASCII-versus-EBCDIC `tr` behavior.
- `_LT_PROG_XSI_SHELLFNS`: emits shell helper functions into the generated libtool config file, choosing either fast XSI implementations or portable Bourne/`sed`/`expr` fallbacks based on the probe results.

The chunk is M4/autoconf generator code. Most visible shell functions are not executed while reading `libtool.m4`; they are written to `$cfgfile` through here-documents and executed later by generated libtool scripts.

## APIs And Generated Interfaces

Visible M4/autoconf surface:

- `AU_ALIAS([LT_AC_PROG_SED], [AC_PROG_SED])`: keeps the obsolete macro name available for older `configure.ac` inputs.
- `_LT_CHECK_SHELL_FEATURES`: records shell capability variables for later libtool generation.
- `_LT_PROG_XSI_SHELLFNS`: writes function definitions into `$cfgfile`.

Generated shell helper API in the XSI branch:

- `func_dirname file append nondir_replacement`: sets `func_dirname_result` using `${1%/*}` or the fallback replacement.
- `func_basename file`: sets `func_basename_result` using `${1##*/}`.
- `func_dirname_and_basename file append nondir_replacement`: sets both dirname and basename results without delegating.
- `func_stripname prefix suffix name`: removes literal prefix and suffix using shell parameter expansion, with a temporary assignment for old `pdksh`.
- `func_opt_split option`: splits `--name=value`-style input into `func_opt_split_opt` and `func_opt_split_arg`.
- `func_lo2o object`: maps `*.lo` to `*.${objext}` and leaves other names unchanged.
- `func_xform libobj-or-source`: rewrites the last suffix to `.lo`.
- `func_arith arithmetic-term...`: stores arithmetic expansion output in `func_arith_result`.
- `func_len string`: stores shell string length in `func_len_result`.

Generated shell helper API in the Bourne-compatible branch:

- `func_dirname`, `func_basename`, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, and `func_len` provide the same result-variable contract using `$ECHO`, `$SED`, precomputed sed scripts such as `$dirname`, `$basename`, `$lo2o`, and `expr`.
- `func_dirname_and_basename` is intentionally not emitted in this branch because `general.m4sh` already supplies a portable implementation.

Generated append helper:

- `func_append var value`: emitted after the XSI/Bourne branch. It uses shell `+=` when `lt_shell_append=yes`, otherwise it falls back to `eval "$var=$old$value"`.

## Control Flow

`_LT_CHECK_SHELL_FEATURES` runs configure-time probes in sequence:

1. Initializes `xsi_shell=no`.
2. Runs a subshell that checks XSI-style `${var##*/}`, `${var%/*}`, `${var%"$var"}`, arithmetic expansion `$(( 1 + 1 ))`, and `${#var}`. If all tests pass, it sets `xsi_shell=yes`.
3. Reports and records `xsi_shell` through `AC_MSG_RESULT` and `_LT_CONFIG_LIBTOOL_INIT`.
4. Initializes `lt_shell_append=no`.
5. Runs a subshell that tries `eval "$[1]+=\$[2]"` after `set foo baz`; if `foo` becomes `barbaz`, it sets `lt_shell_append=yes`.
6. Reports and records `lt_shell_append`.
7. Tests whether `(MAIL=60; unset MAIL)` succeeds; chooses `lt_unset=unset` or `lt_unset=false`, then declares it with `_LT_DECL`.
8. Detects ASCII versus EBCDIC by translating `X` to octal `101`; selects `lt_SP2NL` and `lt_NL2SP` commands accordingly.
9. Declares the selected space/newline conversion commands with `_LT_DECL`.

`_LT_PROG_XSI_SHELLFNS` performs generation-time branching:

1. Switches on `$xsi_shell`.
2. For `yes`, appends a here-document containing shell-parameter-expansion implementations to `$cfgfile`.
3. For all other values, appends Bourne-compatible helper functions using `$ECHO`, `$SED`, `expr`, and existing sed expressions.
4. Switches on `$lt_shell_append`.
5. Emits the `func_append` implementation that matches the earlier append-assignment probe.

## State

Configure-time state introduced or updated:

- `xsi_shell`: `yes` when the shell supports the tested XSI constructs; otherwise `no`.
- `lt_shell_append`: `yes` when the shell supports `var+=value` assignment through `eval`; otherwise `no`.
- `lt_unset`: either `unset` or `false`, abstracting whether `unset` is safe to use.
- `lt_SP2NL` and `lt_NL2SP`: platform-specific `tr` command strings for converting spaces to newlines and newlines to spaces.

Generated-script state contract:

- Each generated helper writes to a named global result variable such as `func_dirname_result`, `func_basename_result`, `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, or `func_len_result`.
- The functions avoid returning values on stdout except through these result variables, which is important because generated libtool code composes them in shell-heavy paths.
- The here-documents append to `$cfgfile`, so correctness depends on `$cfgfile` already being initialized and writable by earlier libtool generation code.

## Dependencies

M4/autoconf dependencies visible in this chunk:

- `m4_defun`, `AU_ALIAS`, `dnl`, and M4 quoting conventions.
- `AC_MSG_CHECKING` and `AC_MSG_RESULT` for configure output.
- `_LT_CONFIG_LIBTOOL_INIT` for carrying discovered shell settings into the generated libtool configuration.
- `_LT_DECL` for declaring substituted libtool variables.

Shell/generator dependencies:

- `$cfgfile`: destination file for emitted shell functions.
- `$ECHO` and `$SED`: portable echo and sed commands configured elsewhere.
- `$dirname`, `$basename`, and `$lo2o`: sed scripts defined outside this range and consumed by Bourne fallbacks.
- `$objext`: object-file suffix used by `func_lo2o`.
- `$max_cmd_len`: fallback value used by the Bourne `func_len` implementation when `expr` fails.
- `expr`, `tr`, `unset`, `eval`, shell `case`, here-documents, parameter expansion, and arithmetic expansion.
- `general.m4sh`: provides the portable `func_dirname_and_basename` referenced but not emitted in the Bourne branch.

## Risks

- The XSI probe is a gate for many generated functions. A false positive would emit `${var##*/}`, `${#var}`, or arithmetic expansion into a shell that cannot run them; a false negative would keep libtool correct but slower.
- The `+=` probe and `func_append` implementation use `eval` with positional parameters. Callers must pass a trusted variable name as the first argument; arbitrary names or shell metacharacters would be unsafe.
- The helper functions communicate through global result variables. Nested or concurrent use in generated shell code can overwrite results if callers do not consume them immediately.
- `func_stripname` documents strict prefix/suffix limitations: no globbing or regex special characters, hashes, or percent signs. Violating those assumptions has different failure modes in the XSI and sed branches.
- Bourne fallbacks depend on sed scripts and shell variables defined outside this chunk. Incorrect `$dirname`, `$basename`, `$lo2o`, `$ECHO`, or `$SED` values would break generated helpers even though this chunk's branching is correct.
- `func_len` in the Bourne branch falls back to `$max_cmd_len` if `expr` fails. That avoids hard failure but can silently overestimate a string length.
- ASCII/EBCDIC detection and `tr` command selection are fragile by design because older platform `tr` implementations handle escapes differently; the Solaris 8 `/usr/ucb/tr` note explains one such portability constraint.
- `func_xform` rewrites the last suffix to `.lo`. Inputs with no dot or unusual names rely on sed/parameter-expansion behavior that may not match higher-level expectations unless callers normalize inputs.

## Unresolved Cross-Chunk References

- Line 7302 closes an earlier `m4_ifndef`; the opening macro guard and the definition it protects are outside this requested range.
- `_LT_CONFIG_LIBTOOL_INIT` and `_LT_DECL` are called here but defined elsewhere in `libtool.m4`.
- `$cfgfile` setup and the broader sequence that calls `_LT_PROG_XSI_SHELLFNS` are outside this chunk.
- The sed expressions stored in `$dirname`, `$basename`, and `$lo2o`, plus `$ECHO`, `$SED`, `$objext`, and `$max_cmd_len`, are initialized in other chunks.
- The portable `func_dirname_and_basename` for non-XSI shells comes from `general.m4sh`, not from this chunk.
- Later generated libtool code that calls `func_dirname`, `func_basename`, `func_append`, and the other emitted helpers is outside this line range and is needed to fully assess caller-side assumptions.

