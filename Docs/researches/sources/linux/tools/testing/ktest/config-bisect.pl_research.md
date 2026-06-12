# Research: sources/linux/tools/testing/ktest/config-bisect.pl

## Purpose

`config-bisect.pl` helps bisect a kernel configuration regression by repeatedly merging half of the differences between a known-good and known-bad config, normalizing with oldconfig, and asking the user to classify each result.

## Important APIs/Data Structures

Command-line options `-l` and `-b` select the kernel tree and build directory; positional arguments provide good config, bad config, and optional result `good` or `bad`. `%config_set`, `%config_off`, `%config_ignore`, `%config_list`, `%null_config`, and `%dependency` track config state and dependency effects. `.tmp` copies of good and bad configs preserve bisect endpoints across runs. Helpers such as `run_command()`, `make_oldconfig()`, `assign_configs()`, and prompt functions manage shell commands, normalization, parsing, and user confirmation.

## Control Flow

On the first run, the script copies endpoints to `.tmp`, normalizes them through the selected kernel build, computes differing config symbols, writes a candidate `.config` with about half the differences moved toward bad, and runs oldconfig. On subsequent runs, the user labels the last result good or bad; the corresponding `.tmp` endpoint is updated and the process repeats until no meaningful midpoint remains.

## Dependencies

It depends on Perl, a kernel source tree, GNU make, kernel config targets such as `olddefconfig`, `oldnoconfig`, or `oldconfig`, and filesystem access to overwrite the build `.config`. It shells out extensively.

## Integration Points

The tool is part of ktest workflows for narrowing configuration-caused failures. It can operate in-tree or with `O=` build directories and produces candidate configs for the user or automation to test.

## Risks

It overwrites `.config` in the target build directory and writes `.tmp` files next to supplied configs. Kconfig dependencies can prevent exactly half the changes from applying, so bisect progress is heuristic. Interactive prompts can block automation unless reset options are used. Shell command construction depends on trusted paths and local environment.

## Test/Build Signals

Progress messages show config reads, make oldconfig attempts, command durations, and success/failure. The generated `.config` is the artifact to test. Completion is indicated when the script can no longer produce a distinct midpoint between good and bad endpoints.
