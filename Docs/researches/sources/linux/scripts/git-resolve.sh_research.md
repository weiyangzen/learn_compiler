# Research: sources/linux/scripts/git-resolve.sh

## Purpose
This bash script resolves short git commit IDs, optionally paired with quoted subjects, into full commit hashes. It is intended to repair or validate commit references in messages such as `Fixes:` tags.

## Important APIs/Data Structures
Functions are `usage()`, `convert_to_grep_pattern()`, `git_resolve_commit()`, and `run_selftest()`. Self-test arrays define inputs, expected hashes, and expected exit codes. `--force` allows subject search when the ID prefix has no direct match.

## Control Flow
The script handles `--selftest`, optional `--force`, argument validation, and then calls `git_resolve_commit`. Resolution first uses `git rev-parse --disambiguate`. A single match returns immediately. Ambiguous or forced cases use the supplied subject, converted to a Perl regex where escaped ellipses become wildcard spans, to filter candidate commits or recent `git log --grep` results.

## Dependencies
It depends on bash arrays, git, sed, grep with Perl regex support, and a repository containing the referenced commits. The embedded self-tests depend on particular upstream commit hashes being present.

## Integration Points
Developers can use it from commit-message cleanup tooling or manually when replacing abbreviated IDs with full SHA-1 hashes.

## Risks
Subject parsing strips a narrow `("...")` shape and may mishandle unusual subjects. `--force` searches only recent grep output with `-10`. Regex escaping must preserve intended ellipsis semantics without broad false matches.

## Test/Build Signals
Signals are full hash output on success, exit status 1 for unresolved references, validation errors for missing IDs, and `--selftest` pass/fail summaries.
