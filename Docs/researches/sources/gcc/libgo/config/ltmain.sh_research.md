# Research: sources/gcc/libgo/config/ltmain.sh

## Purpose

`ltmain.sh` is the generated GNU Libtool driver script used by the `libgo` build to normalize platform-specific compiler and linker behavior behind a single CLI. It accepts high-level modes such as `compile`, `link`, `install`, `execute`, `finish`, `uninstall`, and `clean`, then translates those requests into host-aware shell commands and metadata file updates. Within this tree it is effectively the runtime half of libtool: configure-time macros decide policy, and this script enforces that policy during builds and installs.

## Important APIs and Data Structures

- Mode entry points are shell functions such as `func_mode_compile`, `func_mode_link`, `func_mode_install`, `func_mode_execute`, `func_mode_finish`, and `func_mode_uninstall`. Each function consumes the parsed command line and either executes commands immediately or prepares `exec_cmd` for deferred execution.
- Utility functions provide the script’s internal API surface: path helpers (`func_dirname_and_basename`, `func_normal_abspath`, `func_relative_path`), output helpers (`func_echo`, `func_verbose`, `func_error`, `func_fatal_error`), shell quoting helpers (`func_quote_for_eval`, `func_quote_for_expand`), filesystem helpers (`func_mkdir_p`, `func_mktempdir`), and libtool-file predicates (`func_lalib_p`, `func_lalib_unsafe_p`, `func_ltwrapper_*`).
- Libtool metadata files are central data structures. `.lo` files store `pic_object` and `non_pic_object`; `.la` files store `library_names`, `old_library`, `dlname`, `relink_command`, `libdir`, install hooks, and dependency metadata. The script loads them with `func_source`.
- Global state drives behavior across modes: `mode`, `tagname`, `taglist`, `build_libtool_libs`, `build_old_libs`, `pic_mode`, `fast_install`, `objdir`, `host`, `host_os`, `shlibpath_var`, `execute_dlfiles`, `deplibs`, `compiler_flags`, `linker_flags`, `compile_command`, and `finalize_command`.
- Configuration is embedded directly inside the script. Default variables are initialized near the top with shell parameter expansion for external tools like `cp`, `grep`, `ln`, `make`, `mkdir`, `mv`, `rm`, `sed`, and `sh`. Tagged configuration fragments are embedded between `# ### BEGIN LIBTOOL TAG CONFIG` and matching end markers, then extracted by `func_enable_tag` and `func_infer_tag`.

## Control Flow

The script starts by forcing Bourne-shell compatibility, normalizing locale variables, and initializing tool paths plus exit-code constants. It then parses global options early so cheap queries like `--version`, `--features`, and `--config` can exit without traversing the heavier mode logic.

Argument parsing has two stages. First, a front-end parser handles global flags, shorthands such as `compile` or `link`, tag selection, verbosity, and `--mode`. After that, the main block validates macro/script version alignment with `func_check_version_match`, ensures at least one library type is enabled, rejects `-dlopen` outside execute mode, and adjusts the help text for the chosen mode.

Mode dispatch is explicit:

- `compile` parses compiler arguments, separates source file from output name, decides whether PIC and/or non-PIC objects are needed, optionally locks around compilers that cannot combine `-c` and `-o`, runs one or two compiler invocations, and writes a `.lo` descriptor via `func_write_libtool_object`.
- `link` is the largest path. It infers the active tag, classifies arguments (`-L`, `-l`, `.lo`, `.la`, `-dlopen`, `-export-symbols`, `-rpath`, `-module`, `-no-install`, etc.), accumulates dependency state, chooses a `linkmode` based on the output suffix (`.la`, archive, object, or program), and later emits platform-specific compiler/linker commands, wrapper scripts, import libraries, and install-time relink metadata.
- `execute` resolves `-dlopen` inputs into concrete directories, prepends them to the shared-library path variable, unwraps libtool wrapper scripts or executables, restores saved locale variables, and finally `exec`s the target program unless in dry-run mode.
- `install` interprets the install command, distinguishes raw files from `.la` archives and `.lo` objects, installs real shared libraries plus symlink sets, optionally relinks uninstalled libraries into their final prefix, installs libtool metadata, and may schedule a trailing `--finish`.
- `finish` runs configured post-install administrative commands and prints the host-specific post-install guidance for runtime loader search paths.
- `uninstall` and `clean` share `func_mode_uninstall`, which inspects `.la`, `.lo`, and wrapper programs to derive the actual files to delete, then executes `rm` and removes now-empty object directories.

The script ends by either running `exec_cmd`, exiting with the accumulated status, or dispatching one of the late mode handlers (`execute`, `finish`, `install`, `uninstall`/`clean`) after the earlier compile/link branches have had a chance to set up their state.

## Dependencies

- External command dependencies are shell-level tools configured through variables such as `CP`, `GREP`, `SED`, `LN_S`, `MAKE`, `MKDIR`, `MV`, and `RM`. Because these are evaluated dynamically, missing or non-portable implementations surface as runtime failures rather than configure-time errors.
- The script depends on configure-generated variables and embedded platform fragments, including `host`, `host_os`, `objdir`, `pic_flag`, `shrext_cmds`, `hardcode_libdir_flag_spec`, `sys_lib_search_path_spec`, `postinstall_cmds`, `postuninstall_cmds`, and many others injected from libtool’s m4 machinery.
- It depends heavily on the structure of `.la` and `.lo` files produced by earlier libtool stages; invalid or stale metadata is treated as a hard error in most non-dry-run paths.
- The tag mechanism depends on tagged configuration blocks being physically present inside the script. `func_enable_tag` and `func_infer_tag` use `grep` and `sed` to locate and `eval` those blocks at runtime.

## Integration Points

- `ltmain.sh` is consumed by generated Makefiles and compiler driver rules as the executable `libtool` front-end for `libgo`.
- It integrates with configure-time libtool macros such as `LT_INIT` and option handlers from `ltoptions.m4`; those macros generate the embedded variable definitions and tag sections that this script later evaluates.
- The script produces and consumes libtool metadata files (`.lo`, `.la`) that other build steps use for subsequent link, install, execute, clean, and uninstall operations.
- Wrapper script handling integrates uninstalled executables into developer workflows by rewriting arguments to point at the real binary in `$objdir` while adjusting loader paths.
- The install and finish paths integrate with host runtime loader conventions through variables like `shlibpath_var`, `runpath_var`, `hardcode_libdir_flag_spec`, and `finish_cmds`.

## Risks

- The script uses `eval` pervasively for command execution, option expansion, and loading embedded configuration; quoting bugs or malformed metadata can turn into command-injection or hard-to-diagnose shell parsing failures.
- A large amount of behavior is host-conditional. Seemingly small changes can regress one platform family while leaving the primary development platform unaffected.
- `func_mode_link` is extremely stateful and overloaded, so modifications to option parsing can easily break dependency classification, relinking, dlpreopen handling, or wrapper generation.
- Compile-mode locking is a portability workaround, not a robust concurrency primitive. On platforms without `-c -o` support, parallel builds remain fragile and are explicitly called out by the script.
- The script is generated from `ltmain.m4sh`; hand edits risk divergence from upstream libtool sources and can be overwritten by regeneration.
- Because tagged configs and metadata files are sourced directly, stale build artifacts can cause behavior that does not match current configure results.

## Test and Build Signals

- The script embeds user-facing self-checks for `--version`, `--config`, `--features`, and mode-specific `--help`, which are quick sanity signals that parsing and embedded configuration are intact.
- `func_check_version_match` is an important build signal: it aborts if the runtime script revision and the `LT_INIT` macro revision disagree, indicating a broken autoreconf/libtool regeneration state.
- Successful creation of `.lo` files with correct `pic_object` and `non_pic_object` fields is a direct compile-path signal, while successful installation of `.la` libraries and symlink sets signals correct link/install integration.
- Errors mentioning invalid libtool archives, missing `relink_command`, or failure to infer a tag usually point to mismatches between this script and configure-generated metadata rather than isolated compiler failures.
- There are no inline unit tests in the file. Confidence comes from end-to-end build behaviors: compile, link, install, execute, clean, and uninstall flows across supported hosts.
