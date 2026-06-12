# Research: sources/linux/scripts/basic/Makefile

## Purpose

`scripts/basic/Makefile` defines early host-side build artifacts required by kbuild, primarily `fixdep`, plus generated seed/header files needed before selected compiler features are used.

## Important APIs and Data Structures

- `hostprogs-always-y += fixdep` ensures the `fixdep` host program is built.
- `gen-randstruct-seed`, `quiet_cmd_create_randstruct_seed`, and `cmd_create_randstruct_seed` define the randstruct seed generation command.
- The `$(obj)/randstruct.seed` rule runs `scripts/gen-randstruct-seed.sh`.
- The integer-wrap rule touches `include/generated/integer-wrap.h` when `scripts/integer-wrap-ignore.scl` changes.

## Control Flow

kbuild includes this Makefile early. It always builds `fixdep`. If `CONFIG_RANDSTRUCT` is enabled, it adds `randstruct.seed` to `always-y`, causing the seed rule to run when inputs change. If `CONFIG_UBSAN_INTEGER_WRAP` is enabled, it adds the generated integer-wrap header target and uses `if_changed,touch` to force rebuild-sensitive timestamp behavior.

## Dependencies

The file depends on kbuild variables and macros such as `hostprogs-always-y`, `always-y`, `$(CONFIG_SHELL)`, `$(srctree)`, `$(objtree)`, `FORCE`, and `if_changed`. It also depends on `scripts/gen-randstruct-seed.sh` and `scripts/integer-wrap-ignore.scl`.

## Integration Points

`fixdep` integrates with nearly every compiled object by producing `.cmd` dependency fragments. Randstruct seed generation feeds GCC plugin or Clang randstruct builds before compilation. Integer-wrap header timestamping helps trigger full rebuilds when UBSAN integer-wrap ignore policy changes.

## Risks

Because this Makefile participates in early build setup, incorrect dependencies can cause stale build metadata or unnecessary full rebuilds. Randstruct seed generation must happen before code that needs the seed, and the integer-wrap generated header deliberately models broad rebuild invalidation.

## Test and Build Signals

Signals include `scripts/basic/fixdep` being built during `make scripts_basic`, randstruct builds producing `scripts/basic/randstruct.seed`, UBSAN integer-wrap builds updating `include/generated/integer-wrap.h`, and incremental builds correctly rebuilding only when the relevant generator inputs change.
