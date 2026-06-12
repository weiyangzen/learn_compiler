# Research: sources/llvm-project/.github/new-issues-labeler.yml

## Purpose

This YAML file configures automatic labels for newly opened GitHub issues based on issue text matching LLVM project/component keywords and infrastructure triage phrases.

## Important APIs/Data Structures

Top-level keys are label names such as `clang`, `clang-format`, `clang-tidy`, `libc++`, `libc++abi`, `libc`, `flang`, `lld`, `mlir`, `bolt`, `infra:commit-access-request`, `false-positive`, and `false-negative`. Each value is a list containing a regular-expression pattern string.

## Control Flow

There is no executable code in this file. The GitHub labeler automation reads the mapping, evaluates each regex against issue content, and applies matching labels. Patterns use case-insensitive regex delimiters for most project names and word boundaries or negative lookahead to avoid common false matches.

## Dependencies

The file depends on the repository's issue-labeling workflow or app that understands this YAML schema and regex syntax. It also depends on the labels already existing in the repository.

## Integration Points

It integrates with GitHub issue triage. The component labels correspond to LLVM subprojects and tools, while `infra:commit-access-request`, `false-positive`, and `false-negative` support infrastructure and CI/advisor triage workflows.

## Risks

Regexes can over-label or under-label issues depending on wording. Some patterns are intentionally narrow, such as `clang(?!-)`, to avoid matching hyphenated tool names, but that can miss valid references. The `false-positive` and `false-negative` entries lack slash-style regex delimiters unlike most other entries, so correctness depends on the labeler accepting both forms.

## Test/Build Signals

Validation signal comes from issues receiving expected labels after creation. Configuration-level checks would include YAML parsing and sample issue-title/body matches for each regex, but no test file for this configuration is listed in the work item.
