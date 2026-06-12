# Research: sources/llvm-project/.github/new-prs-labeler.yml

## Purpose
Defines the labeler configuration used by the new pull request automation to map changed file globs to LLVM project and subsystem labels.

## Important APIs/data structures
Top-level YAML keys are label names such as `clang:frontend`, `compiler-rt:asan`, and `vectorizers`. Each label maps to a `changed-files` rule containing `any-glob-to-any-file` patterns.

## Control flow
A labeler action reads this file, compares the pull request changed-file list against each glob set, and applies every label whose pattern group matches at least one path.

## Dependencies
Consumed by `.github/workflows/new-prs.yml`; depends on the external labeler action semantics and on repository labels matching these keys.

## Integration points
Integrates pull request triage with code ownership and subsystem routing; many entries are imported or aligned with CODEOWNERS-style path ownership.

## Risks
Large glob map can drift from repository layout or label names; broad patterns can over-label PRs, while missing paths can hide reviewers from relevant changes.

## Test/build signals
Validated indirectly when the new PR labeler workflow runs on `pull_request_target`; YAML syntax and labeler schema compatibility are the main build signals.
