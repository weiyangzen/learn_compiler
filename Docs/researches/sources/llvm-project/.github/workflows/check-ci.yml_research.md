# Research: sources/llvm-project/.github/workflows/check-ci.yml

## Purpose
Runs Python tests for scripts under `.ci` when CI support files change.

## Important APIs/data structures
Single `test-python` job on Ubuntu 24.04 with Python 3.14 and pip cache.

## Control flow
The job sparse-checks out `.ci`, installs all CI and metrics requirements plus pytest, then executes `pytest` from `.ci`.

## Dependencies
Depends on checkout, setup-python, `.ci/all_requirements.txt`, `.ci/metrics/requirements.lock.txt`, and pytest 8.4.1.

## Integration points
Acts as the regression gate for repository CI helper scripts rather than compiler source code.

## Risks
Sparse checkout excludes files outside `.ci`; tests that implicitly need broader repository state would fail or be unrepresentative.

## Test/build signals
The `pytest` run is the direct build/test signal.
