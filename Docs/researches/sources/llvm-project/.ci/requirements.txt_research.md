# Research: sources/llvm-project/.ci/requirements.txt

## Purpose

This is the direct Python requirements file for the LLVM `.ci` scripts.

## Important APIs/Data Structures

It contains exact pins for `junitparser==3.2.0`, `google-cloud-storage==3.3.0`, and `PyGithub==2.8.1`. These correspond to JUnit report parsing, GCS lit timing cache operations, and GitHub PR/comment API access.

## Control Flow

There is no executable control flow. Dependency tooling reads this file directly or uses it as one input to generate `.ci/all_requirements.txt`.

## Dependencies

The three direct dependencies pull transitive packages for XML/report parsing, Google auth/storage clients, HTTP transport, GitHub API models, and cryptography/auth support. The fully resolved graph is in `.ci/all_requirements.txt`.

## Integration Points

`generate_test_report_lib.py` requires `junitparser`, `cache_lit_timing_files.py` requires `google-cloud-storage`, and `premerge_advisor_explain.py` requires `PyGithub`. The lock-file header in `.ci/all_requirements.txt` shows this file is combined with LLDB and MLIR requirements for CI installs.

## Risks

The direct pins must stay compatible with transitive dependencies and consumers. This file alone does not include hash pins, so production CI should use `all_requirements.txt` for reproducibility. Version skew can occur with `.ci/metrics/requirements.txt`, which pins a different PyGithub version.

## Test/Build Signals

Successful generation and installation of `.ci/all_requirements.txt` is the main build signal. Script-level imports in cache, report, and advisor utilities validate that these direct dependencies are available.
