# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/shell.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/analyze.py`
Primary orchestration for `scan-build` and `analyze-build`: creates report dirs, decides whether to intercept or wrap builds, runs analyzer jobs, merges CTU artifacts, and emits reports. Key symbols are `scan_build`, `analyze_build`, `govern_analyzer_runs`, `run`, `run_analyzer`, `report_directory`, CTU helpers (`create_global_ctu_extdef_map`, `merge_ctu_extdef_maps`, `dispatch_ctu`), and flag filtering via `classify_parameters`. It depends on argument parsing, build/wrapper helpers, clang command synthesis, compilation parsing, report generation, and multiprocessing. Integration-wise this is the control plane between captured compile commands and final HTML/plist/SARIF output. Risks: heavy mutation of the shared `opts` dict across continuation-style stages, regex-based exclude matching on raw paths, `get_ctu_config_from_args` checking `args.ctu_phases.dir` even though later code normalizes `args.ctu_dir`, and parallel CTU temp file coordination relying on filesystem conventions rather than locking. Study notes: the pipeline is `run -> arch_check -> language_check -> filter_debug_flags -> dispatch_ctu/run_analyzer`; wrapper mode serializes analyzer config through env vars as JSON/string fields.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/arguments.py`
Defines all CLI parsing and semantic validation for `intercept-build`, `analyze-build`, and `scan-build`. Important pieces are `create_analyze_parser`, `create_intercept_parser`, `normalize_args_for_analyze`, `validate_args_for_analyze`, and `AppendCommaSeparated`; CTU options are represented with `CtuConfig` instances stored into `args.ctu_phases`. Dependencies are `argparse`, logging reconfiguration, checker discovery from `clang.py`, and CTU capability probing. Its integration role is to normalize command-line UX into the attribute contract expected by `analyze.py` and `intercept.py`. Risks: some normalization/validation branches key off `hasattr(args.ctu_phases, "dir")` even though `ctu_dir` is a separate argument, so correctness depends on `CtuConfig` layout; also parser defaults are reused across modes, so missing attributes are intentionally papered over. Study notes: build-command mode injects a fake `args.cdb = "compile_commands.json"` so report generation can treat both modes uniformly.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/clang.py`
Thin wrapper around `clang` subprocess behavior: version probing, frontend argument expansion via `-###`, checker discovery, CTU capability tests, and target triple extraction. Key symbols are `get_arguments`, `get_checkers`, `get_active_checkers`, `parse_checkers`, `is_ctu_capable`, `get_triple_arch`, and `ClangErrorException`. It depends on `run_command` and shell decoding logic because `clang -###` prints a shell-escaped frontend invocation. Integration role: `analyze.py` uses it to construct real analyzer invocations and CTU arch directories; argument parsing uses it for `--help-checkers` and CTU validation. Risks: parsing assumes the last `-###` output line is the frontend command and uses regexes over human-readable text; checker parsing is format-sensitive to `clang -analyzer-checker-help`. Study notes: active-checker detection works by extracting `-analyzer-checker=` flags from expanded analyzer commands across four language modes.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/compilation.py`
Implements compiler-call recognition and compile-command decomposition for C/C++ family tools. Core symbols are `split_command`, `classify_source`, `compiler_language`, the compiler-name regex set, and the interception-specific `IGNORED_FLAGS`. Dependencies are only stdlib `re`, `os`, and `collections`, making this a shared low-level parser for both interception and analysis. Integration role: interception uses it to decide which exec traces become compilation database entries; analysis wrappers use it to decide whether a wrapped invocation should trigger analysis. Risks: option parsing is intentionally shallow and positional, so unusual compiler syntaxes or response files are invisible here; source detection is extension-based unless `-x` is later handled elsewhere. Study notes: `split_command` rejects preprocess-only and dependency-generation actions early, and deliberately strips linker-ish flags to canonicalize compile DB entries.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/intercept.py`
Captures build compiler invocations and emits a `compile_commands.json` database. Important symbols are `capture`, `setup_environment`, `intercept_compiler_wrapper_impl`, `write_exec_trace`, `parse_exec_trace`, `format_entry`, `entry_hash`, and `is_preload_disabled`. Dependencies include `libear` for preload-based tracing, wrapper helpers from `libscanbuild`, command encoding/decoding, and `split_command` for post-processing. Integration role: this is the upstream producer for analyze-from-CDB workflows and for `scan-build --intercept-first`. Risks: trace file format is ad hoc delimiter-based (`GS/RS/US`) and must stay in sync with the C interception library; platform behavior diverges sharply between preload and wrapper modes; duplicate suppression intentionally ignores compiler executable name, which may hide meaningful differences on non-Apple systems. Study notes: output merging supports `--append`, but only existing source files survive final emission.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/report.py`
Consumes analyzer outputs and assembles cover reports, crash listings, and merged SARIF. Key symbols are `document`, `assemble_cover`, `read_bugs`, `read_crashes`, `merge_sarif_files`, parsers (`parse_bug_html`, `parse_bug_plist`, `parse_crash`), and formatting helpers like `commonprefix`, `escape`, and `comment`. It depends on plist/json parsing, clang version lookup, static resource copying, and duplicate filtering. Integration role: this is the terminal reporting stage called by both main entry points after analysis completes. Risks: HTML parsing is based on comment markers embedded in analyzer reports, so format drift in clang HTML output would break extraction; SARIF merge mutates nested `message` objects recursively and assumes embedded links only need run-index rewrites. Study notes: HTML report generation is skipped when no bugs/crashes are found, while SARIF merge still produces `results-merged.sarif` if SARIF per-run files exist.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/scanview.css`
Static stylesheet for generated HTML reports. It defines table-heavy legacy presentation (`SUMM_DESC`, `DESC`, `Q`, form table classes) and is copied verbatim into analyzer output directories by `report.copy_resource_files`. Integration role is purely UI, but it is build/package relevant because report generation assumes these assets exist beside `index.html`. Risk is duplication drift with the older Perl `scan-build` asset copies elsewhere in the tree.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/selectable.js`
Adds checkbox-driven bug-row filtering to generated HTML reports. Main functions are `SetDisplay`, `CopyCheckedStateToCheckButtons`, `returnObjById`, and `ToggleDisplay`, with global state in `NumUnchecked`. It integrates with the checkbox markup emitted by `bug_summary`. Risks: uses old DOM APIs and exact `className == RowClass` matching, so multi-class rows would not behave as expected.

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/sorttable.js`
Vendored generic table sorter used by generated HTML reports. It exposes `sorttable.init/makeSortable/guessType/getInnerText` plus browser-compat event helpers and a stable `shaker_sort`. Integration role is client-side sorting of report tables built by `report.py`. Risks: legacy global-variable style, browser-sniffing, and old IE/Safari compatibility paths make it fragile to maintenance; the numeric regex includes odd currency glyphs, indicating historical encoding drift.

## `sources/llvm-project/clang/tools/scan-build-py/libscanbuild/resources/sorttable.js`
Second copy of the sorttable asset under a different package path, with broadly the same sorter core but an added `searchFiles` function at the end for filename filtering. Integration is unclear from the provided subset, but packaging/tests may rely on one path while runtime copies another. Main risk is duplicated asset forks: behavior can diverge silently because this copy is not byte-identical to the one under `lib/libscanbuild/resources`.

## `sources/llvm-project/clang/tools/scan-build-py/tests/__init__.py`
Top-level unittest suite bootstrap for the Python implementation. It mutates `sys.path` to include the sibling `lib` directory, imports unit and functional test packages, and exposes a `suite()` aggregator. Integration role is test discovery for environments not using automatic package resolution. Risk: manual `sys.path` mutation can hide packaging/import issues that users would see outside the test harness.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/__init__.py`
Empty package marker for functional tests. No logic is visible; its only integration role is enabling package imports.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/__init__.py`
Functional test loader and helper library. It imports test modules in `load_tests`, builds fixture `make` commands via `make_args`, provides quiet subprocess wrappers, and parses the “Report directory created” log line in `call_and_report`. Dependencies are `subprocess`, `re`, and the functional fixture tree. Risks: report-directory discovery is log-format-dependent, so logging changes in `analyze.py` would break many functional tests.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_create_cdb.py`
Functional coverage for `intercept-build` compilation database creation, exit codes, append/overwrite behavior, and command normalization. It drives real builds through fixture Makefiles and inspects emitted JSON counts/commands. Integration role is end-to-end validation of `intercept.capture`, wrapper-vs-preload mode, and `split_command` filtering. Risks: several tests are platform/CI conditional (`TRAVIS`) and assume exact entry counts, so compiler/build-system variation can cause brittleness.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_exec_anatomy.py`
Validates interception across many `exec*`/`posix_spawn*` process creation APIs using a compiled C fixture. It builds the `exec` test program with CMake, runs it under `intercept-build`, and compares result JSON to an expected JSON generated by the fixture itself. Integration role is strong evidence that `libear`/wrapper interception covers child-process anatomy beyond simple compiler invocations. Risk: depends on platform support for the probed exec APIs and toolchain availability (`cmake`, `make`).

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cdb.py`
Exercises `analyze-build` from prepared compilation databases. It checks output-directory retention, exit-code semantics, HTML/plist/SARIF output counts, failure-report generation, and report title behavior. Dependencies are the templated JSON fixture files and filesystem globbing of output artifacts. Risks: file-count assertions couple tests to analyzer output granularity and current report naming conventions.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cmd.py`
Exercises `scan-build-py` against live build commands in both direct-wrapper and intercept-first modes. It verifies report-directory cleanup rules and that both C and C++ compiler interposition paths produce plist reports. Integration role is end-to-end coverage of the top-level command UX, not just library calls. Risk: tests assume command names like `scan-build-py` and `make` are available in PATH and that a single empty translation unit still yields a report.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/exec/CMakeLists.txt`
Build script for the `exec` fixture binary used to test process interception coverage. It probes availability of multiple `exec*` and `posix_spawn*` APIs, emits `config.h`, and builds `main.c` with GNU-source enabled and C99 flags. Integration role is fixture configuration, not product code. Risk: function availability is platform-dependent, so resulting expected behavior varies by host.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/exec/config.h.in`
Template header for the `exec` fixture. It materializes CMake probe results into `HAVE_*` feature macros consumed by `main.c`. Integration role is ABI/config glue between CMake detection and C fixture compilation. Risk is minimal; correctness depends on probe names matching the C source conditionals.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/exec/main.c`
Fixture program that spawns `/usr/bin/cc` through many exec/spawn variants and writes expected compilation-database JSON alongside created source files. Important pieces are environment access portability (`get_environ`), expected-output helpers, `FORK` macro, one `call_*` function per process API, and `wait_for`. It integrates with `test_exec_anatomy.py` by producing the golden JSON for interception comparison. Risks: hardcoded compiler paths (`/usr/bin/cc`), hand-written JSON emission, and global mutable state make it intentionally fixture-like rather than robust production C.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-one.c`
Negative analyzer fixture: includes a nonexistent header to force a compiler/analyzer failure path. Integration role is validating failure-report generation and non-clean report directories. Risk/study note: this is a pure compile-break test, not a semantic analyzer bug.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-two.c`
Second negative fixture with a syntax error (`int test() { ;`). Used to force analyzer/compile failure in a different way than missing headers. Good for ensuring broken TUs still exercise crash/failure reporting paths.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/clean-one.c`
Clean fixture source exporting `do_nothing_loop`. It includes the shared header and does a simple loop with no intended analyzer findings. Integration role is baseline “no bug” coverage in clean builds.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/clean-two.c`
Second clean fixture calling `do_nothing_loop` and returning a squared value. It depends on `clean-one.h` and `<stdlib.h>` but contains no obvious analyzer issue. Integration role is multi-file clean-build coverage.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/compilation_database/build_broken.json.in`
Template compilation database mixing clean files, broken files, and analyzer-triggering files. Important detail is command-string quoting/spacing variety (`"-Dvariable=value with space"`, `-I ./include`, gcc/cc/g++ alternation), which exercises shell decoding and compilation parsing. Integration role is a prepared input for `analyze-build` broken-case tests. Risk: commands are synthetic and assume the analyzer treats `main.c`/fixture paths consistently across hosts.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/compilation_database/build_clean.json.in`
Minimal clean compilation database template used to confirm empty-result behavior. It contains only `main.c`, `clean-one.c`, and `clean-two.c` commands with mixed compiler spellings and quoting patterns. Integration role is verifying report-dir deletion and zero-bug exit status.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/compilation_database/build_regular.json.in`
Regular compilation database template combining clean files with bug-emitting fixtures `emit-one.c` and `emit-two.c`. It is the main positive dataset for report-count and exit-code tests. Study note: command diversity also covers shell encode/decode and parser normalization.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-one.c`
Positive analyzer fixture meant to emit a bug under assertion/division flow: `div_test` loops from `i = 0`, so `div(0, 0)` is reachable. It also contains dead-simple extra code in `do_nothing`. Integration role is analyzer detection coverage, especially around assertion-enabled paths and integer divide-by-zero.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-two.c`
Positive analyzer fixture for null dereference: `bad_guy_test` passes a null pointer to `bad_guy`, which dereferences it immediately. Integration role is a straightforward crash/null-deref warning source. Study note: useful for verifying duplicate suppression and multi-bug report counting.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/include/clean-one.h`
Tiny shared header declaring `do_nothing_loop`. Integration role is ensuring include-path handling in fixture compilation databases and make-based builds.

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/main.c`
Minimal `main` returning 0, used as a benign TU in fixture builds and compilation databases. It helps ensure tools handle projects with a mix of bug-free and bugful files.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/__init__.py`
Unit-test package loader that imports all module-level test files and exposes `load_tests`. Integration role is explicit unittest aggregation. Risk: eager imports mean any missing optional dependency breaks all unit discovery early.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_analyze.py`
Unit coverage for analysis orchestration: report-directory ordering, flag filtering, analyzer invocation/failure forwarding, debug-flag forcing, language/arch continuations, `require` decorator behavior, CTU map merging, and source-to-AST mapping. It treats `libscanbuild.analyze` as `sut` and uses a `Spy` continuation to validate continuation-style data flow. Integration role is safeguarding the most stateful library module. Risk/study note: many tests depend on a real `clang` binary and actual analyzer outputs, so these are closer to narrow integration tests than pure units.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_clang.py`
Covers `clang.py`: version lookup, `-###` expansion parsing, checker discovery, active-checker predicates, CTU capability failure, and triple extraction. Dependencies include a working `clang` and the test tempdir helper. Integration role is protecting the subprocess/parsing boundary with clang. Risk: output-format changes in clang can break tests without any Python code change.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_compilation.py`
Validates compiler-name detection, command splitting, source classification, and flag filtering in `compilation.py`. It exercises many executable naming patterns and command forms, including mixed linker/compile flags. Integration role is foundational because interception and wrappers both rely on this parser. Study note: tests document the intended shallow parser contract better than the implementation comments alone.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_intercept.py`
Unit coverage for interception utilities: `format_entry` filtering/normalization and Darwin SIP preload detection logic. It synthesizes fake `csrutil` scripts on PATH to exercise `is_preload_disabled`. Integration role is focused validation of platform gating and trace-to-CDB conversion. Risk: SIP detection behavior is inherently environment-sensitive and only loosely unit-testable.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_libear.py`
Very small tests for `libear.TemporaryDirectory`, checking cleanup on normal exit and exceptions. Integration role is basic assurance for the tempdir abstraction that larger interception tests depend on.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_report.py`
Extensive unit coverage for report parsing/formatting and SARIF merging. It tests HTML/plist crash parsing, path chopping/common-prefix logic, and complex SARIF run-index rewriting including double-digit overflow cases. Integration role is important because report correctness is largely parser/string-processing driven. Risk/study note: these tests imply SARIF merge semantics are append-only across runs, not structural deduplication.

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_shell.py`
Unit tests for shell command encode/decode symmetry and quoting edge cases. It documents the expected handling of spaces, quotes, redirection characters, and `-DKEY="VALUE"` forms. Integration role is protecting compilation DB command serialization and clang `-###` decoding assumptions.

## `sources/llvm-project/clang/tools/scan-build/CMakeLists.txt`
CMake install/build script for the older Perl-based `scan-build` tool. It conditionally stages bin/libexec/man/share assets, handles Windows batch wrappers and Apple-specific `set-xcode-analyzer`, and defines an aggregate `scan-build` target plus install targets. Integration role is packaging, not analyzer logic. Risk: asset lists are manually duplicated and platform-conditional, so stale installs are possible if sources evolve without updating these loops.

## `sources/llvm-project/clang/tools/scan-build/bin/scan-build.bat`
Windows batch shim forwarding to Perl `scan-build`. Its only role is launch indirection for installed Windows environments. Risk: assumes Perl and the script name are discoverable via `-S`.

## `sources/llvm-project/clang/tools/scan-build/libexec/c++-analyzer.bat`
Windows batch shim forwarding to Perl `c++-analyzer`. Packaging-only glue; same Perl/PATH assumption risk as other batch wrappers.

## `sources/llvm-project/clang/tools/scan-build/libexec/ccc-analyzer.bat`
Windows batch shim forwarding to Perl `ccc-analyzer`. Same integration role and operational assumptions as the sibling batch files.

## `sources/llvm-project/clang/tools/scan-build/share/scan-build/scanview.css`
Installed CSS asset for the legacy Perl `scan-build` HTML reports. It matches the Python copy’s basic styling, so packaging expects these UIs to remain visually compatible. Main risk is drift across duplicated asset copies.

## `sources/llvm-project/clang/tools/scan-build/share/scan-build/sorttable.js`
Installed JS sorter asset for the legacy Perl `scan-build` reports. It is similar to the Python vendored sorter but this copy also includes a `searchFiles` helper for filename filtering at the end. Integration risk is duplicated, partially divergent frontend logic across Python and Perl report trees.

## `sources/llvm-project/clang/tools/scan-view/CMakeLists.txt`
CMake packaging script for the separate `scan-view` tool. It stages the `scan-view` launcher plus Python/UI support files into `bin` and `share/scan-view`, creates a `scan-view` target, and optional install target. Integration role: this is the companion viewer invoked by messages emitted from `report_directory` and legacy scan-build flows. Risk: packaging-only duplication pattern mirrors `scan-build`, so install manifests can drift from runtime expectations.
