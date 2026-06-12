# Research: sources/llvm-project/.github/workflows/release-asset-audit.py

## Purpose
Audits GitHub release assets to ensure uploaders are authorized for each release major version.

## Important APIs/data structures
Functions include `_is_valid`, `_get_uploaders`, `_get_major_release_version`, `_write_comment_and_exit_with_error`, and `main`.

## Control flow
The script iterates repository releases, derives major version from release title, selects allowed uploaders, prints asset metadata, and writes a `comment` file plus exits nonzero on unauthorized uploader.

## Dependencies
Depends on PyGithub, release title format `LLVM X.Y.Z(-rcN)`, hard-coded uploader allowlists, and a token passed as argv.

## Integration points
Used by `release-asset-audit.yml` to protect release page integrity and file notification issues.

## Risks
Hard-coded allowlists require maintenance; unparseable titles fail the audit even if assets are valid.

## Test/build signals
Zero exit status for all assets or generated `comment` artifact on failure are the signals.
