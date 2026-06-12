# Research: sources/linux/scripts/kconfig/merge_config.sh

## Purpose
`merge_config.sh` merges a base kernel configuration and one or more fragment files, warns about overrides or redundant entries, optionally runs a Kconfig fill target, and verifies requested values against the resulting `.config`.

## Important APIs/Data Structures
- Options include `-m`, `-n`, `-r`, `-y`, `-O`, `-s`, `-Q`, and `-h`.
- Key variables include `RUNMAKE`, `ALLTARGET`, `WARNREDUN`, `BUILTIN`, `OUTPUT`, `STRICT`, `CONFIG_PREFIX`, `WARNOVERRIDE`, `KCONFIG_CONFIG`, `TMP_FILE`, and `STRICT_MODE_VIOLATED`.
- The embedded awk programs parse config assignment lines and `# CONFIG_FOO is not set` lines according to `CONFIG_PREFIX`.

## Control Flow
The script parses options, establishes the output `.config`, creates an empty base file if needed, copies the base to a temp file, then processes fragments one by one. For each fragment, awk records fragment entries, streams the current temp config, warns or fails on overrides in strict mode, preserves built-in `y` over module `m` when `-y` is passed, and appends remaining fragment lines. With `-m`, it writes the merged file directly. Otherwise it runs `make KCONFIG_ALLCONFIG=<tmp> <target>`, then awk compares requested merged values against the effective config and optionally fails strict mode.

## Dependencies
It depends on POSIX shell utilities, `mktemp`, `readlink`, `sed`, `make`, and awk from `AWK` or default `awk`. It also depends on a Kconfig make target such as `alldefconfig` or `allnoconfig`.

## Integration Points
Kernel builders and CI use this script to compose config fragments before a normal Kconfig resolution pass. `KCONFIG_ALLCONFIG` passes the merged fragment into Kconfig, while `KCONFIG_CONFIG` and `O=` control output location.

## Risks
The script uses shell word splitting for fragment lists, so paths with whitespace are risky. `STRICT_MODE_VIOLATED` is referenced after conditional assignments and relies on shell behavior in current control paths. The awk logic treats `=n` and `is not set` as equivalent in several but not all contexts. Dependency-missed symbols can only be detected after running make.

## Test/Build Signals
Tests should cover duplicate fragments, override warnings, strict failure, redundant warnings, `-y` built-in preservation, `-m` no-make output, `-O` output directories, custom `CONFIG_` prefix, allnoconfig versus alldefconfig, and final mismatch warnings for dependency-filtered symbols.
