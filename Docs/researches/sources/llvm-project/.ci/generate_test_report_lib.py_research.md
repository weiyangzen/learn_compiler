# Research: sources/llvm-project/.ci/generate_test_report_lib.py

## Purpose

This library parses JUnit XML and ninja logs and turns them into markdown summaries for LLVM CI. It also determines whether failures are all explained by the premerge advisor so caller scripts can decide whether to treat a failure as already known.

## Important APIs/Data Structures

Important exports include `FailureExplanation` `TypedDict`, `find_failure_in_ninja_logs`, `get_failures`, `are_all_failures_explained`, `generate_report`, `load_info_from_files`, `generate_report_from_files`, and `compute_platform_title`. Constants include `SEE_BUILD_FILE_STR`, `UNRELATED_FAILURES_STR`, and `NINJA_LOG_SIZE_THRESHOLD`. JUnit parsing uses `junitparser.JUnitXml` and recognizes `junitparser.Failure` results.

## Control Flow

Ninja logs are scanned for `FAILED:` lines, with special handling to ignore outer runtimes ninja failures after `ninja: build stopped:` and to include nearby preceding diagnostic lines. `generate_report` collects failed tests, test counts, advisor explanations, and ninja failures. It then renders one of several report shapes: no tests, build failure before tests, normal pass/fail test counts, test failures, or passing tests with a separate build failure. If the UTF-8 report exceeds `size_limit`, it recursively regenerates a compact report without individual failure bodies.

## Dependencies

The module depends on `junitparser` and Python `platform` and `typing.TypedDict`. It expects JUnit objects exposing suites, test counts, skipped/failure counts, testcase class/name, and result text. Ninja logs are passed as lists of stripped strings.

## Integration Points

`generate_test_report_github.py` uses it for GitHub step summaries. `premerge_advisor_explain.py` uses `load_info_from_files`, `get_failures`, `find_failure_in_ninja_logs`, and `generate_report` with advisor explanations. `premerge_advisor_upload.py` uses the same parsing to upload failure records. Shell scripts pass it `test-results.*.xml` and `ninja*.log` artifacts.

## Risks

Ninja parsing is heuristic and depends on log formatting around `FAILED:` and progress lines. Only `Failure` results are collected, so other JUnit result types may be ignored. The default mutable argument `failure_explanations_list=[]` is safe here because it is not mutated, but remains a style risk. The recursive size-limit path drops explanations unless explicitly passed through, because the recursive call does not forward `failure_explanations_list`.

## Test/Build Signals

`generate_test_report_lib_test.py` covers ninja parsing edge cases, no-test outcomes, passing and failing JUnit reports, build failures after tests, report size limiting, advisor explanations, and end-to-end file loading. CI signal is readable markdown in GitHub summaries and advisor comments, with expected boolean classification for known failures.
