# Research: sources/gcc/libstdc++-v3/scripts/update_release_branch.sh

## Purpose
Performs a narrow post-branch maintenance update for libstdc++ manual XML files when a new GCC release branch is created. It rewrites trunk-oriented text and links to point at the release series.

## Important APIs/data structures
- Positional parameter `major=$1` is the only input.
- Three `sed -i` commands encode the actual transformation rules.

## Control flow
- Validates that the argument is a non-zero integer using arithmetic evaluation.
- Rewrites status text in `doc/xml/manual/status_cxx*.xml`.
- Appends `?h=releases%2Fgcc-<major>` to selected cgit links in allocator manual pages.
- Rewrites the `Invoking-GCC` manual URL in `using.xml` to the `gcc-<major>.1.0` branch documentation.

## Dependencies
- Bash arithmetic evaluation and GNU `sed -i`.
- Assumes the referenced manual XML files exist and contain the expected exact text patterns.

## Integration points
- Intended for release-engineering workflow on a freshly created release branch.
- Only touches documentation, not build products or source logic.

## Risks
- Edits are pattern-based and in-place; if documentation text changes, replacements may silently miss targets.
- The script hard-codes GCC manual URL shapes and cgit query conventions.
- No dry-run or backup mode is provided.

## Test/build signals
- No listed build rule calls it; it is a manual release-maintenance tool.
- Validation is mainly textual diff review plus successful manual/documentation generation after the rewrite.
