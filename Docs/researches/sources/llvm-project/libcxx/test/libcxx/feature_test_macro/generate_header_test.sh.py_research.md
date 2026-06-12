# Research: sources/llvm-project/libcxx/test/libcxx/feature_test_macro/generate_header_test.sh.py

## Purpose
Unit-tests libc++ per-header feature-test macro test generation using the feature-test-macro generator utilities and the local JSON fixture.

## Important APIs/Data Structures
Important APIs/data structures include Python `unittest`, `sys.path` injection for the libc++ `utils` directory, `FeatureTestMacros`, and expected dictionaries/lists embedded in the test case. This file also compares complete generated header-test text for representative headers.

## Control Flow
Lit invokes the script with `%{python}` and arguments for the utils directory, `test_data.json`, and sometimes an output directory. The script deletes those arguments from `sys.argv`, imports generator helpers, builds a `unittest.TestCase`, and asserts exact generated values.

## Dependencies
Depends on directives `UNSUPPORTED: no-threads`, the local `test_data.json`, and generator code in libc++ `utils`.

## Integration Points
These tests guard the pipeline that turns feature-test macro metadata into generated libc++ conformance files. Failures indicate generator, schema, or metadata regressions before regenerated files are committed.

## Risks
Exact string comparisons are intentionally brittle: whitespace, dialect labels, header ordering, and availability annotations can all break tests. Because the utilities are imported from `%{libcxx-dir}/utils`, local environment substitutions must be correct.

## Test/Build Signals
This is a Python lit shell test run through `%{python}`; unittest/process exit status drives success. Lit directives present: UNSUPPORTED: no-threads.
