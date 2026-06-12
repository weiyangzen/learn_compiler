# Research: sources/linux/tools/perf/perf-completion.sh

## Purpose

`perf-completion.sh` provides bash and zsh shell completion for the `perf` command, including subcommands, long options, event names, PFM events, metrics, and selected nested subcommands.

## Important APIs/Data Structures

- Compatibility helpers:
  - `__my_reassemble_comp_words_by_ref()`
  - `__perf_get_comp_words_by_ref()`
  - `__perf__ltrim_colon_completions()`
- Completion helpers:
  - `__perfcomp()`
  - `__perfcomp_colon()`
  - `__perf_prev_skip_opts()`
  - `__perf_main()`
- Bash entry point `_perf()` is registered with `complete`.
- Zsh entry point `_perf()` is registered with `compdef`.

## Control Flow

The script first provides fallback implementations for bash-completion helpers if the system versions are missing. `__perf_main()` finds the current perf subcommand by walking backward through words, then completes top-level commands/options, event names after `-e/--event` for `record`, `stat`, and `top`, PFM events after `--pfm-events`, metrics after `-M/--metrics`, nested subcommands for selected commands, and long options for the active command. Bash setup adjusts word-break behavior for comma and colon handling, gets current word state, and calls `__perf_main()`. Zsh setup defines zsh-specific completion wrappers and delegates to the same main logic.

## Dependencies

- Requires the `perf` executable to support `--list-cmds`, `--list-opts`, and `list --raw-dump ...`.
- Uses shell glob extended matching syntax such as `@(...)`.
- Optionally reads `/sys/bus/event_source/devices/cpu/events` for CPU PMU event names, excluding aarch64.
- Integrates with bash-completion or zsh `compinit`/`compdef` when available.

## Integration Points

- Sourced by shell startup or installed completion systems.
- Calls into the actual `perf` binary for authoritative commands, options, events, metrics, and PFM event names.
- Handles colon/comma completion for perf event syntax.

## Risks

- Completion speed depends on invoking `perf list --raw-dump` and reading sysfs during completion.
- Some variables are global and loosely scoped, which is normal for completion scripts but can interact with shell state.
- The aarch64 sysfs special case is narrow; other systems without CPU event files may still see errors.
- zsh and bash paths share logic but use different word indexing and completion APIs, so changes need testing in both shells.

## Test/Build Signals

- In bash, sourcing the file should register `complete -F _perf perf`.
- In zsh, sourcing should register `compdef _perf perf`.
- Typing `perf <TAB>`, `perf record --<TAB>`, `perf stat -e <TAB>`, and `perf stat -M <TAB>` should produce context-aware candidates.
- If `perf` is not in PATH, the bash completion registration is skipped.
