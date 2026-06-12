# Research: sources/gcc/ltmain.sh

## Purpose

`ltmain.sh` is the generated GNU libtool driver script vendored into GCC. It is the operational core behind the project's `libtool` wrapper, providing mode-specific behavior for compiling libtool objects, linking shared/static libraries and wrapper executables, installing/uninstalling artifacts, adjusting runtime library paths, and printing configuration/help. In this repository copy it is a large, host-sensitive shell program generated from `ltmain.m4sh`, not a hand-maintained minimal wrapper.

## Important APIs/data structures

- Top-level mode handlers:
  - `func_mode_compile()`
  - `func_mode_link()`
  - `func_mode_execute()`
  - `func_mode_install()`
  - `func_mode_finish()`
  - `func_mode_uninstall()`
- Core support functions:
  - messaging/error helpers such as `func_echo`, `func_warning`, `func_fatal_error`
  - quoting/execution helpers `func_quote_for_eval`, `func_show_eval`, `func_show_eval_locale`
  - path manipulation helpers `func_dirname_and_basename`, `func_normal_abspath`, `func_relative_path`
  - libtool-file inspectors `func_lalib_p`, `func_lalib_unsafe_p`, `func_ltwrapper_script_p`, `func_ltwrapper_executable_p`
  - file generators `func_write_libtool_object`, `func_emit_wrapper`, `func_emit_cwrapperexe_src`, `func_generate_dlsyms`
  - archive helpers `func_extract_an_archive`, `func_extract_archives`
- Global state variables that drive behavior across modes:
  - `mode`, `nonopt`, `preserve_args`, `exec_cmd`, `exit_status`
  - tool variables such as `CC`, `LTCC`, `LD`, `AR`, `RANLIB`, `SED`, `SHELL`
  - host-configuration variables embedded from libtool configuration blocks
  - library-path variables like `shlibpath_var`, `runpath_var`, `hardcode_libdir_flag_spec`
  - object/layout variables like `objdir`, `objext`, `libext`, `build_libtool_libs`, `build_old_libs`
- Generated metadata files:
  - `.lo` libtool object files written by `func_write_libtool_object`
  - `.la` libtool archive metadata written inside `func_mode_link`
  - wrapper scripts / wrapper executables for uninstalled programs

These globals and generated sidecar files are the main data structures of the script; libtool's logic is largely stateful shell programming over them.

## Control flow

The script begins with shell-normalization and environment setup, including locale coercion to `C`, command defaults, and foundational helper functions. It then performs an early, comprehensive option parse. A shorthand first argument like `compile` or `link` is rewritten to `--mode ...`, global options such as `--debug`, `--tag`, `--quiet`, and `--mode` are processed, and host-specific duplication rules are established. Before any mode work proceeds, `func_check_version_match` verifies that the embedded script revision matches the M4 macro revision that generated the surrounding build machinery.

After validation, dispatch is mode-driven. `func_mode_compile` parses a compiler command line, determines the source and target `.lo` name, infers the active tag, decides whether PIC and/or non-PIC objects must be built, handles platforms lacking `-c -o`, emits lockfiles when needed, runs the actual compile commands, and writes the resulting `.lo` metadata file that records PIC/non-PIC object names.

`func_mode_link` is the dominant control path. It first performs a preliminary scan for `-shared`/`-static` semantics, then iterates through all remaining arguments while tracking state machines such as `prev` for options requiring values. During this pass it classifies inputs into ordinary objects, libtool objects, convenience libraries, dependency libraries, runpath requests, export-symbol directives, dlopen/dlpreopen requests, and compiler/linker flags. It resolves `.lo` and `.la` files by sourcing their metadata, computes compile-time versus finalize-time dependency and rpath sets, generates symbol-table objects when preloading is requested, decides whether wrappers or relinking are required on the current host, executes the actual link command(s), builds wrapper scripts or wrapper executables for uninstalled programs, optionally constructs old-style static archives, and finally writes `.la` metadata describing the resulting library.

`func_mode_execute` handles runtime execution through wrapper resolution and temporary library-path setup. It processes `-dlopen` inputs, converts wrapper scripts/executables back to their underlying programs, exports the appropriate shared-library path variable, restores user locale settings, and sets `exec_cmd` to the final program invocation. `func_mode_install` parses the installation command and options, distinguishes directories from file destinations, installs shared libraries, symlinks, pseudo-archives, static archives, libtool objects, or wrapper-managed executables as appropriate, and may queue a follow-up `--finish` command. `func_mode_finish` runs post-install library path maintenance commands and prints operator guidance. `func_mode_uninstall` and the shared `clean` path remove libtool sidecar files, generated wrappers, shared-library symlinks, and archived artifacts based on `.la`/`.lo` metadata.

The script ends by checking `exec_cmd`. Modes like `execute` and some `install` flows populate it for deferred execution; otherwise invalid or missing modes terminate with help output.

## Dependencies

- Bourne-compatible shell semantics with many portability accommodations for `zsh`, IRIX, Tru64, MKS sh, and other hosts.
- Standard command-line tools: `cp`, `grep`, `egrep`, `fgrep`, `ln`, `make`, `mkdir`, `mv`, `rm`, `sed`, plus compilers/linkers/ar/ranlib selected by generated configuration.
- Embedded libtool configuration variables generated by Autoconf/M4, including tag-specific compiler/linker commands and platform capability flags.
- Metadata contracts for `.lo` and `.la` files, which are repeatedly sourced as shell fragments.
- Host OS detection across many platforms, especially Windows-family targets, Darwin, Solaris, Linux, BSDs, HP-UX, AIX, and others.

## Integration points

`ltmain.sh` is tightly integrated with GCC's Autotools/libtool build pipeline. `ltgcc.m4` and related M4 files generate configuration blocks that are inserted into this script and selected by `--tag`. Build rules invoke the final `libtool` wrapper, which delegates into these mode functions for nearly every compilation, link, install, and cleanup step involving shared libraries or libtool-managed programs.

The script also integrates with generated artifacts as a protocol:

- `.lo` files encode PIC/non-PIC object mapping for later link/install/uninstall stages.
- `.la` files encode library names, dependency libraries, install locations, relink commands, and dlopen metadata.
- Wrapper scripts and Windows wrapper executables provide a development-time execution environment before installation.

Because the script `source`s metadata files as shell code, those files are not passive records; they directly participate in later mode execution.

## Risks

- The implementation is highly stateful shell code with many global variables and host-specific branches. Small edits can cause distant regressions across modes or platforms.
- `func_mode_link` sources `.lo` and `.la` files and trusts the variable assignments inside them. That is standard libtool behavior, but it means metadata files are executable shell inputs rather than inert data.
- Correctness depends on the ordering of many transformations: flag parsing, tag inference, dependency classification, relink decisions, rpath computation, and wrapper generation. Refactors are high risk.
- Portability complexity is extreme. This copy contains thousands of lines of OS-specific conditionals and compiler-flag cases, so changes validated on one host may regress another host silently.
- There are numerous dynamic `eval` sites (`func_show_eval`, relink command construction, configuration extraction), which are necessary for libtool's design but amplify quoting and injection hazards if upstream metadata is malformed.
- Some cleanup/install flows are partly best-effort. For example, relinking during install can warn and continue in some paths, and wrapper/temporary-directory cleanup depends on traps and command success.

## Test/build signals

- The strongest signal is successful end-to-end build behavior: `libtool --mode=compile/link/install/clean` must work across the configured host/toolchain matrix.
- `func_check_version_match` is an explicit build-integrity signal; it aborts when the script revision and M4 macro revision diverge.
- Mode help blocks and numerous fatal diagnostics provide observable failure points for malformed invocations, missing files, invalid metadata, unsupported paths, or configuration mismatches.
- The presence of generated wrapper scripts, `.lo` files, `.la` files, and relink commands is a concrete artifact-level signal that the script is performing its integration role.
- There are no embedded unit tests; validation is dominated by Autotools/libtool/GCC bootstrap and platform regression tests that exercise the various modes under real build/install scenarios.
