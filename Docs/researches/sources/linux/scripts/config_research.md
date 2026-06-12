# Research: sources/linux/scripts/config

## Purpose
`scripts/config` edits a kernel `.config` file from the command line. It enables, disables, modularizes, sets string or numeric values, undefines symbols, queries state, inserts options after anchors, and can refresh via `make oldconfig`.

## Important APIs/Data Structures
`CONFIG_` is the configurable symbol prefix. `checkarg()` strips the prefix and optionally uppercases symbols. Text helpers `txt_append()`, `txt_subst()`, and `txt_delete()` rewrite files through `.swp` temporaries. `set_var()` and `undef_var()` implement config mutation. Commands are buffered in `CMDS` so `--file` can be processed before edits.

## Control Flow
The script first extracts `--file`, then iterates commands. Each command validates its required arguments, normalizes symbol names according to `--keep-case`, and edits `$FN`. Query mode prints `n`, `undef`, or the unquoted value. `--refresh` runs `yes "" | make oldconfig KCONFIG_CONFIG=$FN`.

## Dependencies
It is Bash using `sed`, `grep`, `tr`, `mv`, `yes`, and `make`. It assumes Linux kconfig line formats such as `CONFIG_FOO=y` and `# CONFIG_FOO is not set`.

## Integration Points
This utility is used by kernel build scripts, CI fragments, and developers to programmatically adjust `.config` before running kconfig refresh or builds. The `CONFIG_` environment variable lets other Kconfig namespaces reuse it.

## Risks
The script does not validate symbols against Kconfig; invalid edits are deferred to the next make invocation. Sed regexes use symbol text in patterns, so unusual prefixes or unescaped names can be risky. Updates are not atomic beyond `mv` of temporary files, and concurrent edits to the same `.config` can race.

## Test/Build Signals
Signals include correct `.config` line replacement, no duplicate enabled/disabled entries for the same symbol, expected `--state` output, and successful `make oldconfig` after `--refresh`. Tests should cover prefixed inputs, `--keep-case`, escaped quotes in strings, and `--*-after` insertion.
