# Research: sources/llvm-project/.ci/premerge_advisor_upload.py

## Purpose

This script uploads observed build/test failure information to the LLVM premerge advisor service so future premerge runs can identify already-known failures.

## Important APIs/Data Structures

The main API is `main(commit_sha, workflow_run_number, build_log_files)`. `PREMERGE_ADVISOR_URLS` lists two upload endpoints. The uploaded JSON has `source_type`, `base_commit_sha`, `source_id`, `failures`, and `platform` fields. Failure records are `{name, message}` pairs from JUnit failures or parsed ninja failures.

## Control Flow

The entry point parses commit SHA, workflow run number, and log files. It skips upload on ARM64/AArch64. `main` loads logs, extracts JUnit failures if present, otherwise extracts ninja failures, determines `source_type` from `GITHUB_ACTIONS`, builds platform text from system and machine, and POSTs the same JSON to every configured advisor URL with a five-second timeout.

## Dependencies

The script depends on `requests`, Python `argparse`, `os`, `platform`, `sys`, and adjacent `generate_test_report_lib`. It requires log files in the same formats used by the report generator.

## Integration Points

`.ci/utils.sh` calls this script from its exit trap when the build return code is nonzero, using `GITHUB_RUN_NUMBER` for GitHub Actions or `BUILDBOT_BUILDNUMBER` for postcommit CI. Uploaded data feeds the advisor service queried by `premerge_advisor_explain.py`.

## Risks

POST failures are not checked or retried, so uploads can silently fail unless requests raises an exception. The endpoints are hard-coded IP addresses. If both JUnit and ninja failures exist, only JUnit failures are uploaded because ninja parsing is used only when no test failures exist. A short timeout limits blocking but may be too aggressive under network load.

## Test/Build Signals

There is no direct unit test in the listed files. Indirect validation comes from report-library tests for failure extraction. Operational signal is successful HTTP POST to advisor endpoints during failing CI runs; absence of upload exceptions keeps the exit trap moving.
