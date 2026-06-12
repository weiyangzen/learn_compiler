# Research: sources/gperf/gitsub.sh

## Purpose
`gitsub.sh` manages dependency subdirectories in a git checkout, covering both plain subcheckouts and git submodules. It replaces direct `git submodule` usage with a more explicit interface tailored to package-maintainer workflows and optional alternate source directories.

## Important APIs/Data Structures
The script exposes three operations: `pull`, `upgrade`, and `checkout`.
Key helper functions are `func_usage`, `func_version`, `func_fatal_error`, `func_warning`, `func_note`, `func_validate`, `func_cleanup_current_git_clone`, `func_pull`, `func_upgrade`, and `func_checkout`.
State is tracked through shell variables such as `subcheckout_names`, `submodule_names`, `srcdirvar`, `srcdir`, `path`, `needs_init`, and `url`, all derived from `.gitmodules` and optional `<SUBDIR>_SRCDIR` environment overrides.

## Control Flow
Startup parses global `--help`/`--version` and dispatches to one of the three modes. The script then reads `.gitmodules` through `git config --file` to discover configured dependency names. `func_validate` is the central gate: it resolves environment overrides, determines whether a dependency is a subcheckout or submodule, validates on-disk state, and decides whether initialization is needed. `func_pull` performs `git pull`, `git clone`, or `git submodule init/update` depending on dependency type and current state. `func_upgrade` updates existing clones, with special handling for submodules that fetch and merge the tracked remote branch. `func_checkout` checks out an explicit revision in an existing dependency checkout. The final `case "$mode"` block parses per-mode arguments and either operates on a named dependency or loops across all configured ones.

## Dependencies
The script requires a POSIX shell, `git`, a `.gitmodules` file in the top-level checkout, and network access for clone/fetch/pull operations. It also uses utilities such as `sed`, `tr`, and `find`.

## Integration Points
`autopull.sh` delegates directly to `gitsub.sh pull`.
`autogen.sh` expects a dependency directory such as `gnulib/` to exist after `gitsub.sh pull`, unless a `GNULIB_SRCDIR` override is set.
The environment-variable override model lets developers point gperf at a separate dependency checkout without rewriting local repository metadata.

## Risks
The script mixes support for subcheckouts and submodules, so correctness depends on `.gitmodules` matching the actual filesystem state.
It executes destructive cleanup for failed clones (`rm -rf "$path"`), which is safe for incomplete clones but raises the cost of incorrect path resolution.
Branch inference in `func_upgrade` relies on remote-branch naming and may behave unexpectedly in detached or unusual submodule states.

## Test/Build Signals
Success is operational: the targeted dependency directories exist in the expected checkout form after `pull`, `upgrade`, or `checkout`.
The script contains many explicit fatal validations and explanatory messages, which act as built-in negative-path tests for misconfigured `.gitmodules`, conflicting directory states, and unsupported arguments.
