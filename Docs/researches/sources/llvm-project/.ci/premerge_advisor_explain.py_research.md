# Research: sources/llvm-project/.ci/premerge_advisor_explain.py

## Purpose

This script asks the LLVM premerge advisor service whether current build/test failures are already known, generates a markdown report, and writes a JSON comments file for the GitHub issue-write workflow.

## Important APIs/Data Structures

Important constants are `PREMERGE_ADVISOR_URL` and `COMMENT_TAG`. Functions are `get_comment_id(platform, pr)`, `get_comment(github_token, pr_number, body)`, and `main(commit_sha, build_log_files, github_token, pr_number, return_code)`. The advisor request contains `base_commit_sha`, `platform`, and `failures`, where failures are `{name, message}` records.

## Control Flow

`main` loads JUnit and ninja logs, extracts test failures or build failures, and builds an advisor explanation request. On nonzero return code, it calls the advisor service and accepts JSON explanations from HTTP 200 responses. It generates a report using `generate_test_report_lib`, wraps it in a tagged GitHub comment object, suppresses comments for passing jobs with no existing comment, writes `comments-<system>-<machine>`, and returns whether all failures were explained.

## Dependencies

The script depends on `requests`, `PyGithub`, Python `argparse`, `platform`, `sys`, `json`, and adjacent `generate_test_report_lib`. It requires a GitHub token, PR number, build return code, base commit SHA, and log file paths.

## Integration Points

`.ci/utils.sh` invokes it in GitHub Actions when `GITHUB_PR_NUMBER` is set. The output comments file is intended for a separate issue-write workflow. Exit behavior is important: on ARM64/AArch64 the script exits with the original build return code; otherwise, explained failures can cause a zero exit status so known failures do not fail the workflow.

## Risks

The advisor URL is an internal Kubernetes service, so availability is environment-dependent. The HTTP timeout is short and non-200 responses only print the reason. Existing comment detection scans PR issue comments for a platform-specific hidden tag. If GitHub API access fails, comment generation fails. The comment filename includes platform fields and is written in the current working directory.

## Test/Build Signals

No listed unit test directly covers this wrapper. Indirect signals come from `generate_test_report_lib_test.py`. Operational signals are printed advisor JSON or reason strings, `Wrote comments to comments-...`, correct comment update IDs, and expected workflow exit code behavior for explained versus unexplained failures.
