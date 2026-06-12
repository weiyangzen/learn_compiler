# Research: sources/linux/scripts/diffconfig

## Purpose
`diffconfig` compares two Linux `.config` files and prints sorted semantic configuration changes instead of noisy textual diff output. It can also emit merge-style Kconfig lines.

## Important APIs/Data Structures
`readconfig(config_file)` returns a dictionary of config symbol names without `CONFIG_` mapped to values, using `n` for `# CONFIG_FOO is not set`. `print_config()` formats removed, added, and changed entries. `show_diff()` owns CLI parsing and diff generation.

## Control Flow
The script handles help and `-m`, chooses `.config.old` and `.config` by default, optionally prefixed by `KBUILD_OUTPUT`, reads both configs, prints removed keys, prints changed keys, then prints added keys. `main()` catches broken pipes and redirects stdout to `/dev/null`.

## Dependencies
It uses Python `sys` and `os`. It depends on kernel `.config` line syntax and normal filesystem access.

## Integration Points
This is a developer utility for reviewing config deltas after `oldconfig`, defconfig changes, or manual config edits. Merge-style output can be used as a fragment starting point.

## Risks
The parser assumes lines ending in ` is not set` have the exact kernel comment format and strips by fixed indices. It ignores comments and ordering. Quoted strings are preserved as raw values, so only exact string differences are shown.

## Test/Build Signals
Signals are sorted `-`, `+`, and `old -> new` lines or valid merge-style `CONFIG_` lines. Tests should include unset-to-y, y-to-unset, added symbols, removed symbols, string values, `KBUILD_OUTPUT`, and piped output to `head`.
