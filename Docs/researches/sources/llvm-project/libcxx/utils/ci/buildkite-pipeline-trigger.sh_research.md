# Research: sources/llvm-project/libcxx/utils/ci/buildkite-pipeline-trigger.sh

## Purpose
Decides whether to upload the libc++ Buildkite pipeline for a monorepo pull request.

## Important APIs/Data Structures
BUILDKITE_PULL_REQUEST_BASE_BRANCH, MODIFIED_FILES override, git fetch origin, modified_dirs, buildkite-agent pipeline upload.

## Control Flow
The script fetches origin, computes changed file paths against the PR base, extracts top-level directories, and uploads libcxx/utils/ci/buildkite-pipeline.yml only when libcxx/libcxxabi/libunwind/runtimes/cmake changed.

## Dependencies
Depends on git, Buildkite environment variables, buildkite-agent, and the pipeline YAML.

## Integration Points
Runs as the lightweight trigger job for LLVM monorepo Buildkite events.

## Risks
Diff base availability and modified file overrides affect triggering. Top-level directory filtering can miss indirect dependencies outside the listed set.

## Test/Build Signals
Signals are stderr logs of modified files/directories and either pipeline upload or no-op output.
