# Research: sources/linux/arch/powerpc/kernel/prom_init_check.sh

## Purpose
`prom_init_check.sh` is a build-time guardrail for `prom_init.o`. It prevents early-boot code growth from accidentally introducing unsupported symbol dependencies or mutable data sections.

## Important APIs/Data Structures
- `has_renamed_memintrinsics()`: checks Kconfig state to decide whether the compiler emits `memcpy/memset` or `__memcpy/__memset`.
- `WHITELIST`: the allowed undefined-symbol set for `prom_init.o`.
- `check_section(file, section)`: validates that selected sections have zero size.
- Inputs are `NM="$1"` and `OBJ="$2"`, so the script is intended to be driven by the build system.

## Control Flow
- The script first derives the allowed memory helper names from KASAN-related config.
- It iterates over every undefined symbol from `nm -u "$OBJ"`, normalizes PPC64 function-descriptor names by stripping a leading `.`, and checks them against `WHITELIST`.
- It also whitelists compiler-generated register save/restore helpers via shell pattern matches.
- Any unapproved symbol sets `ERROR=1` and prints a diagnostic.
- `check_section()` then rejects non-empty `.data`, `.bss`, and `.init.data` sections.
- The script exits with the aggregated error status.

## Dependencies
- Relies on `grep`, `objdump`, `awk`, shell pattern matching, and an `nm` binary supplied by the build.
- Reads `KCONFIG_CONFIG` and optionally `KBUILD_VERBOSE` from the environment.
- Its whitelist is synchronized with symbols intentionally referenced by `prom_init.c`.

## Integration Points
- This script is part of the `prom_init.c` build discipline rather than runtime execution.
- It encodes the contract that `prom_init.o` must stay self-contained enough to execute before the normal kernel environment exists.

## Risks
- The whitelist must be maintained when `prom_init.c` legitimately gains a new dependency; otherwise valid changes fail the build.
- Conversely, careless whitelist expansion weakens the protection and allows early-boot coupling to spread.
- Tool output format changes in `nm` or `objdump` would break validation.

## Test/Build Signals
- The script itself is a build signal: success means `prom_init.o` still obeys strict early-boot constraints.
- It explicitly tests for unwanted mutable sections, which is important because `prom_init.c` expects its state in `.bss.prominit`.
- Verbose builds can emit per-symbol checks when `KBUILD_VERBOSE` includes `1`.
