# Research: sources/linux/scripts/check-git

## Purpose

`check-git` succeeds only when the kernel source tree is a valid Git repository at its top level.

## Important APIs and Data Structures

- `srctree="$(dirname $0)/.."` locates the source root relative to the script.
- `git -C "${srctree}" rev-parse --verify HEAD` checks that a commit exists.
- `git -C "${srctree}" rev-parse --show-cdup` checks that the script's source root is not a subdirectory within another worktree context.

## Control Flow

The script runs two Git checks and exits one on either failure. If both checks pass, it reaches the end and exits zero.

## Dependencies

It depends on POSIX shell and Git. It assumes the script resides in `scripts/` under the source tree.

## Integration Points

kbuild or helper scripts can use it as a lightweight prerequisite check before using Git metadata for version strings, change detection, or generated files.

## Risks

Source archives without `.git` fail even though they can be valid build inputs. The unquoted `test -z $(...)` expression relies on Git output being empty or simple. Worktrees or unusual repository layouts may need careful handling.

## Test and Build Signals

Signals include exit zero in a normal top-level Git checkout, exit one in an exported source tree without Git metadata, and exit one if the resolved source root is not the repository root.
