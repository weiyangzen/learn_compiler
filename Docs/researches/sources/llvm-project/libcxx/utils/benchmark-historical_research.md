# Research: sources/llvm-project/libcxx/utils/benchmark-historical

## Purpose
Runs libc++ benchmarks across a list of historical commits and stores consolidated LNT text files.

## Important APIs/Data Structures
directory_path, whitespace_separated, resolve_commit, main, build_cmd invoking build-at-commit, test_cmd invoking test-at-commit, consolidate-benchmarks output.

## Control Flow
The script reads whitespace-separated commits, resolves each SHA, skips/overwrites/appends existing output according to --existing, builds libc++ into a temp install, runs benchmarks with lit options, then consolidates benchmark results to <sha>.lnt.

## Dependencies
Depends on git, Python tempfile/subprocess/pathlib, sibling utilities build-at-commit, test-at-commit, and consolidate-benchmarks.

## Integration Points
Feeds historical performance analysis and compare-benchmarks workflows.

## Risks
It uses ArgumentError without importing it, which would fail if lit options are malformed. subprocess.call for tests does not enforce success before consolidation, by design or oversight.

## Test/Build Signals
Signals are generated .lnt files, subprocess failures from build/consolidation, and dry-run logging.
