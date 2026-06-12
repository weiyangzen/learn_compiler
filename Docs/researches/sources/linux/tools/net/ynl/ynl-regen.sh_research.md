# Research: sources/linux/tools/net/ynl/ynl-regen.sh

## Purpose

`ynl-regen.sh` regenerates checked-in YNL-generated C artifacts by scanning files for generation metadata comments.

## Important APIs and Data Structures

The script uses `TOOL` for `pyynl/ynl_gen_c.py`, `force` for `-f`, `search` for `-p`, `KDIR` for the kernel root, `files` from `git grep`, `params` parsed from `YNL-GEN` comments, and `args` parsed from `YNL-ARG` comments.

## Control Flow

It parses options, locates the kernel tree, changes into the search root, finds files containing `YNL-GEN kernel|uapi|user`, extracts the source YAML and generation mode/header-source parameters, optionally skips outputs newer than the YAML unless forced, and invokes `ynl_gen_c.py --cmp-out` with the recorded mode and arguments.

## Dependencies

The script depends on Bash, `realpath`, `dirname`, `git grep`, `sed`, and the Python generator. It also assumes generated files preserve the expected metadata comments.

## Integration Points

It is referenced in generated file headers and provides the reproducible regeneration path for user, kernel, and UAPI artifacts.

## Risks

Parsing uses shell arrays from comment text, so spaces or unusual quoting in arguments can break. Freshness comparison only checks output versus YAML timestamp, not generator changes. Search defaults to the inferred kernel root.

## Test and Build Signals

Good signals are `GEN` lines for stale or forced outputs, `SKIP` lines for fresh outputs, no generator failures, and no diffs when regeneration is expected to be stable.
