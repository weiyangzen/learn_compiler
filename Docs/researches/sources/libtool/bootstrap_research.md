# Research: sources/libtool/bootstrap

## Purpose
This is libtool’s generated bootstrap driver for checked-out sources. It orchestrates prerequisite-tool validation, optional gnulib and translation updates, libtool/gettext/autoreconf regeneration, and maintainer hygiene around bootstrapping an Autotools tree from version-controlled inputs.

## Important APIs/data structures
- Top-level orchestration functions: `func_bootstrap`, `func_init`, `func_prep`, `func_reconfigure`, `func_fini`.
- Option-parser framework imported inline through hookable functions such as `func_options`, `func_parse_options`, and `func_validate_options`.
- Resource guards of the form `require_*`, for example `require_buildtools_uptodate`, `require_gnulib_tool`, `require_libtoolize`, `require_macro_dir`, and `require_package_*`.
- Key extracted configuration variables: `build_aux`, `macro_dir`, `package`, `package_name`, `package_version`, `package_bugreport`, `gnulib_*`, `local_gl_path`, `source_base`, `tests_base`, and `vc_ignore_files`.
- External command helpers: `func_find_tool`, `func_extract_trace`, `func_show_eval`, `func_check_versions`, and translation helpers such as `func_update_po_files`.

## Control flow
Execution enters `func_bootstrap`, which preserves positional parameters, runs initialization hooks, parses command-line options, performs preparation, reconfigures the package, updates `.version`, and finalizes. Preparation checks tool versions, confirms the tree is suitable for bootstrapping, configures merge-driver support, reports discovered `grep`/`sed`, and optionally refreshes translation files. Reconfiguration determines whether `NEWS`, `README`, and `ChangeLog` shims are needed, runs `autopoint` when gettext is used, runs `libtoolize` before `autoreconf`, invokes `gnulib-tool` in either import or update mode, and finally runs `autoreconf --install` with the right copy/symlink/force/verbose settings. The resource-management layer lazily derives configuration from `configure.ac`, `Makefile.am`, `gnulib-cache.m4`, `.gitmodules`, and the environment, caching each successful probe by replacing `require_*` hooks with `:`. Finalization updates gettext configuration, cleans dangling symlinks and unused macros, emits recommendations, checks whether the checked-in bootstrap script is stale relative to gnulib sources, and prints the final `./configure` handoff message.

## Dependencies
- POSIX shell plus extensive utility use: `sed`, `grep`, `expr`, `find`, `sort`, `wc`, `cmp`, `git`, `mkdir`, `ln`, `rm`, `rsync`, and others depending on options.
- Autotools stack and related tools discovered dynamically: GNU M4, Autoconf, Automake, Libtoolize, Autopoint, Patch, Gnulib, and optionally Autobuild and SHA1 tools.
- Project metadata files such as `configure.ac`, `Makefile.am`, `bootstrap.conf`, `gnulib-cache.m4`, `.gitmodules`, `po/Makevars.template`, and `build-aux/git-version-gen`.

## Integration points
- Directly coupled to `configure.ac` via `func_extract_trace`, which extracts macro arguments like `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_MACRO_DIRS`, `LT_INIT`, and `AM_GNU_GETTEXT_VERSION`.
- Interacts with gnulib submodules or clones, the translation project, git configuration, ignore files, and local patch overlays.
- Generates or refreshes bootstrap outputs expected by the rest of the build, including `aclocal.m4`, `configure`, helper scripts, `.version`, gettext files, and makefile inputs.

## Risks
- The script is large and highly stateful, with many cached `require_*` side effects and hookable extension points; small changes can alter ordering-sensitive bootstrap behavior.
- It relies heavily on regex-based macro extraction and repository conventions, so unconventional `configure.ac` formatting or macro indirection can break automatic discovery.
- Several operations mutate the working tree, fetch from the network, and manage submodules or clones, which can surprise users in partially checked-out or locally modified trees.
- Portability is intentionally broad, but the script contains many shell-compatibility branches and external-tool heuristics that are easy to regress.

## Test/build signals
- Early failures from `func_check_versions` provide a structured table of missing or too-old prerequisites.
- Successful completion prints `Done.  Now you can run './configure'.`
- Additional signals include generated `bootstrap.new` when the checked-in script is stale, updated `.version`, refreshed translation files, and failures from `autopoint`, `libtoolize`, `gnulib-tool`, or `autoreconf` when the bootstrap pipeline is unhealthy.
