# Research: sources/llvm-project/bolt/utils/nfc-check-setup.py

## Purpose
This Python script prepares a BOLT build directory for no-functional-change comparison by building current and comparison revisions of `llvm-bolt`, optionally creating a wrapper setup.

## Important APIs/data structures
It defines helpers `get_relevant_bolt_changes`, `get_git_ref_or_rev`, `switch_back`, and `main`. Command-line options include build directory, `--create-wrapper`, `--check-bolt-sources`, `--switch-back`, and `--cmp-rev`.

## Control flow
The script locates the LLVM source directory from `CMakeCache.txt`, builds current `llvm-bolt`, renames it to `.new`, optionally marks relevant source changes, stashes local changes if needed, checks out the comparison revision, builds old `llvm-bolt`, renames it to `.old`, optionally generates wrapper config and symlink, then switches back if requested.

## Dependencies
It depends on Python standard modules, `git`, `cmake --build`, a BOLT build tree with `CMakeCache.txt`, and `llvm-bolt-wrapper.py`.

## Integration points
It automates setup for the wrapper-based NFC comparison workflow in BOLT development.

## Risks
It performs git checkout and stash operations in the source tree, so interrupted runs can leave the repository at the comparison revision unless `--switch-back` succeeds. It removes any existing `bin/llvm-bolt` before rebuilding.

## Test/build signals
Successful completion reports that the build directory is ready and, if wrapper mode is enabled, shows lit commands for running BOLT tests.
