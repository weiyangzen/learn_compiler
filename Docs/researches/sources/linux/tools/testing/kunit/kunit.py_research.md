# Research: sources/linux/tools/testing/kunit/kunit.py

## Purpose
Implements the KUnit user-facing command-line wrapper. It configures kernels, builds them, executes KUnit through UML or QEMU, parses KTAP output, prints summaries, and optionally emits JSON.

## Important APIs/data structures
Defines `KunitStatus`, `KunitResult`, and request dataclasses for config, build, parse, exec, and full run operations. Public workflow helpers include `config_tests()`, `build_tests()`, `exec_tests()`, `parse_tests()`, `run_tests()`, `tree_from_args()`, and `main()`. CLI options cover build directory, Kconfig fragments, architecture, QEMU args, filters, isolation mode, raw output, summaries, failures-only output, and JSON.

## Control flow
`main()` builds an argparse tree for `run`, `config`, `build`, `exec`, and `parse`, massages pseudo-boolean flags like `--json`, changes to the kernel root, and dispatches to a handler. `run` performs config, build, then exec; `exec` can list tests, list attributes, list suites, or run once/per-suite/per-test. Execution streams kernel output into `parse_tests()`, which either prints raw output or delegates to `kunit_parser` and `kunit_json`.

## Dependencies
Depends on Python 3.7+, `argparse`, `os`, `time`, `shlex`, `kunit_kernel`, `kunit_parser`, `kunit_json`, and `kunit_printer`. It also assumes it lives under `tools/testing/kunit` so `get_kernel_root_path()` can locate the source root.

## Integration points
It is the top-level entry used by developers, bash completion, and `run_checks.py`. It creates `kunit_kernel.LinuxSourceTree`, consumes `kunit_parser.TestCounts`, and emits `kunit_json.Metadata` with architecture and build directory.

## Risks
Argument massage for pseudo-boolean flags is intentionally hacky and can surprise new options. `_list_tests()` computes `lines` but filters the original output iterable, so behavior depends on `run_kernel()` returning replayable/list-like data. Repeated isolated runs aggregate counts but share parser/output paths. Build directory defaults are environment-sensitive through `KBUILD_OUTPUT`.

## Test/build signals
`kunit_tool_test.py` covers CLI dispatch, raw output, filters, Kconfig path handling, isolation, completion options, and JSON interactions. Practical validation is `./tools/testing/kunit/kunit.py run`, `build`, `exec`, and `parse` against known KTAP logs.
