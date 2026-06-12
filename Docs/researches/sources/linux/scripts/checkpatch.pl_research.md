# Research: sources/linux/scripts/checkpatch.pl

## Purpose

`checkpatch.pl` is the Linux kernel patch and source style checker. It accepts patch files, source files, standard input, or git commits/ranges and reports style, metadata, documentation, spelling, API, and maintainability issues as `ERROR`, `WARNING`, or optional `CHECK` diagnostics. It can also list diagnostic types, filter diagnostics by type, emit verbose descriptions from the checkpatch documentation, and produce experimental one-line fixes.

The script is intentionally heuristic. It is not a compiler or parser; it builds enough lexical and contextual state from diffs or source-file-generated diffs to catch common kernel submission problems before review.

## Important APIs/Data Structures

- Command-line interface: implemented with `Getopt::Long`, including `--patch`, `--file`, `--git`, `--strict`, `--types`, `--ignore`, `--show-types`, `--max-line-length`, `--root`, `--fix`, `--fix-inplace`, `--codespell`, `--typedefsfile`, and `--kconfig-prefix`.
- Global option state: variables such as `$quiet`, `$verbose`, `$tree`, `$chk_signoff`, `$chk_patch`, `$file`, `$git`, `$check`, `$summary`, `$fix`, `$root`, `$max_line_length`, `$tabsize`, and `${CONFIG_}` control the entire run.
- Diagnostic filtering: `%use_type`, `@use`, `%ignore_type`, and `@ignore` select which diagnostic types are emitted. `show_type()` enforces the filter.
- Diagnostic reporting: `ERROR()`, `WARN()`, and `CHK()` wrap `report()`, update counters, and mark the current file dirty. `report()` handles colors, terse/emacs/showfile formatting, type labels, test-only filtering, and one-time verbose help text.
- Input buffers: `@rawlines` holds input lines as read; `@lines` and fix-related arrays (`@fixed`, `@fixed_inserted`, `@fixed_deleted`) support transformed line analysis and optional rewrite output.
- Type regex state: `build_types()` synthesizes large regular expressions such as `$Type`, `$Declare`, `$NonptrType`, and `$Modifier` from built-in type/modifier lists plus file-discovered or user-provided typedefs.
- Lexical helpers: `sanitise_line()`, `annotate_values()`, `ctx_statement*()`, `ctx_block*()`, and related functions classify strings, comments, parenthesis depth, and statement boundaries without doing a full C parse.
- External word/type sources: `$spelling_file`, `$codespellfile`, `$conststructsfile`, `$docsfile`, and an optional `$typedefsfile` feed spelling, const-struct, verbose diagnostic, and type-recognition behavior.
- Kernel-tree helpers: `top_of_kernel_tree()`, `git_is_single_file()`, `git_commit_info()`, `is_maintained_obsolete()`, and `is_SPDX_License_valid()` connect checks to the surrounding source tree and git repository when available.

## Control Flow

Startup initializes defaults, adjusts `--color` handling so an empty optional argument does not consume the next positional argument, and parses command-line options. Help or invalid options exit through `help()`. Some options are mutually exclusive, such as `--git` with `--file` or fix mode.

Configuration and reference data are loaded before scanning. The script may read `.checkpatch.conf`, verbose diagnostic descriptions from `Documentation/dev-tools/checkpatch.rst`, spelling dictionaries, `const_structs.checkpatch`, and user typedefs. It also builds core regular expressions for C type recognition.

If `--git` is used, positional arguments are expanded into a concrete list of non-merge commit IDs using `git log`. Each commit is later converted into a patch with `git format-patch -M --stdout -1`.

For every input argument:

1. The script decides the input mode: git commit patch, source file wrapped by `diff -u /dev/null`, stdin, or plain patch file.
2. Lines are read into `@rawlines`; display names are derived from filename, commit subject, or stdin `Subject:`.
3. `process($filename)` performs the main patch/source analysis, using many local checks over diff metadata, added/removed/context lines, commit message text, signatures, paths, declarations, comments, macros, SPDX tags, spelling, and kernel API conventions.
4. The file result affects process exit status.
5. Per-file global buffers and discovered file-local type/modifier lists are reset.

At shutdown, the script can show which diagnostic types were used/ignored, warn about old Perl versions that reduce detection quality, print false-positive reporting advice, and exit nonzero when any selected check failed.

## Dependencies

- Perl core modules: `strict`, `warnings`, `POSIX`, `File::Basename`, `Cwd`, `Term::ANSIColor`, `Encode`, and `Getopt::Long`.
- External programs when enabled or applicable: `git`, `diff`, `python3`, `scripts/get_maintainer.pl`, and `scripts/spdxcheck.py`.
- Kernel tree files: `Documentation/dev-tools/checkpatch.rst`, `scripts/spelling.txt`, `scripts/const_structs.checkpatch`, `include/*.h`, `.git`, and optionally `.checkpatch.conf`.
- Optional codespell dictionary: default `/usr/share/codespell/dictionary.txt`, or a dictionary discovered through Python's `codespell_lib`, or a user-specified `--codespellfile`.
- Runtime assumptions: best results require a kernel tree root, a git repository for commit mode and cache keys, and Perl at least version 5.10 for recursive regular expressions used by balanced-parenthesis matching.

## Integration Points

- Developer workflow: invoked directly as `scripts/checkpatch.pl` before sending kernel patches.
- Documentation integration: `Documentation/dev-tools/checkpatch.rst` describes CLI behavior and diagnostic types; verbose mode pulls descriptions from this file.
- Git integration: `--git` checks commits/ranges by converting commits into patches and preserving subjects for reporting.
- Build/review ecosystem: process documentation and maintainer guides reference checkpatch as a submission hygiene tool.
- Fix mode: `--fix` and `--fix-inplace` can write corrected patch/source variants, with the non-inplace form using a `.EXPERIMENTAL-checkpatch-fixes` suffix.
- Tree-sensitive checks: SPDX validation, obsolete maintainer status, absolute path resolution, include-derived camel-case allowlists, and const-struct detection depend on local kernel-tree content.

## Risks

- Heuristic parsing can produce false positives and false negatives, especially around complex macros, generated code, architecture-specific syntax, comments, strings, and C constructs that resemble code.
- Many checks rely on global mutable state. Adding rules can accidentally affect later files unless per-file state is reset carefully.
- Optional fix mode is explicitly experimental; line insertions/deletions update diff hunk ranges but can still create malformed or semantically wrong output.
- Tree-dependent behavior changes when run with `--no-tree`, outside git, with missing documentation/dictionary files, or with stale camel-case caches.
- External command output is parsed textually, so git locale/output changes, missing tools, or unusual repository state can alter behavior.
- Very large patches and broad include scanning may be expensive because the script uses large regular expressions and whole-file buffers.

## Test/Build Signals

- Primary signal is the script's exit status: nonzero when selected diagnostics make an input unclean.
- `--list-types` exercises diagnostic type discovery without reading an input patch.
- `--strict` enables `CHECK` diagnostics and increases coverage for subjective style issues.
- `--show-types`, `--types`, and `--ignore` help validate that new diagnostics are correctly categorized.
- `--file` checks complete source files by generating a diff from `/dev/null`; signoff and fixes-tag checks are disabled in this mode.
- `--git` validates integration with commit extraction and patch generation.
- Linux documentation and process files treat clean checkpatch output as a review-readiness signal, but the script itself notes that human judgment is still required for false positives.
