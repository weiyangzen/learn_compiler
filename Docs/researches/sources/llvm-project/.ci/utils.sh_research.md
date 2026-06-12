# Research: sources/llvm-project/.ci/utils.sh

## Purpose

This Bash utility script provides shared setup, cleanup, artifact collection, reporting, and premerge advisor integration for the Linux and Windows monolithic CI scripts.

## Important APIs/Data Structures

It sets `set -ex` and `set -o pipefail`, computes `MONOREPO_ROOT` and `BUILD_DIR`, deletes the build directory, resets sccache stats, installs Python requirements, and defines `at-exit` plus `start-group`. It exports `PIP_BREAK_SYSTEM_PACKAGES=1`.

## Control Flow

On source, the script removes `${BUILD_DIR}`, resets sccache, registers `at-exit` as an EXIT trap, installs `.ci/all_requirements.txt`, and optionally downloads lit timing files on non-ARM64 GitHub Actions runners. At process exit, `at-exit` captures the return code, creates artifacts, emits sccache stats, copies logs/XML, generates GitHub summaries, optionally runs advisor explain for PRs, uploads failing-run data to advisor services, and exits with advisor-adjusted status on GitHub Actions.

## Dependencies

It depends on Bash, Git, sccache, pip/Python, the CI Python scripts in `.ci`, and environment variables such as `GITHUB_ACTIONS`, `GITHUB_STEP_SUMMARY`, `GITHUB_PR_NUMBER`, `GITHUB_TOKEN`, `GITHUB_RUN_NUMBER`, `BUILDBOT_BUILDNUMBER`, `POSTCOMMIT_CI`, and `RUNNER_ARCH`.

## Integration Points

`monolithic-linux.sh` and `monolithic-windows.sh` source this file. Its artifact and report paths feed GitHub Actions summaries and premerge advisor workflows. `start-group` emits GitHub `::group::` markers, Buildbot-style markers under `POSTCOMMIT_CI`, or plain text locally.

## Risks

Sourcing the file immediately deletes `${BUILD_DIR}`, so callers must set that variable carefully. The exit trap has many side effects and can change the final GitHub Actions exit code based on advisor explanations. Missing environment variables in non-GitHub failing runs could affect advisor upload. `echo "::endgroup"` is emitted before every GitHub group start, including the first group.

## Test/Build Signals

Signals include successful dependency installation, sccache stats in logs and artifacts, copied `ninja*.log` and `test-results.*.xml`, GitHub step summaries, advisor comment files, and correct final exit status. There is no direct shell unit test in the listed files.
