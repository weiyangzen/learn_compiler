# Research: sources/linux/tools/bpf/bpftool/token.c

## Purpose
`token.c` implements `bpftool token show/list`, reporting BPF filesystem mounts that were created with delegation options for BPF tokens.

## Important APIs/Data Structures
The `sets[]` table maps output headers such as `allowed_cmds` to mount option keys such as `delegate_cmds`. Helpers parse comma-separated mount options and colon-separated delegation values.

## Control Flow
`do_token()` dispatches to show/list/help. `show_token_info()` opens `/proc/mounts`, iterates mount entries, filters BPF mounts with any delegate option, and prints each entry in plain or JSON mode. Plain mode lays values out in fixed columns; JSON mode emits arrays for each delegation set.

## Dependencies
The file depends on libc mount table APIs (`setmntent()`, `getmntent()`, `endmntent()`), bpftool JSON writer globals, and common command/error helpers from `main.h`.

## Integration Points
This command surfaces kernel BPF token delegation policy from bpffs mount options, complementing bpftool object and feature commands.

## Risks
Parsing is string-based and mutates duplicated option buffers with `strtok_r()`. Mount option key matching only checks prefix followed by `=`, so output depends on exact kernel option names. Empty delegation values are printed as empty arrays in JSON.

## Test/Build Signals
Build is covered by bpftool. Runtime tests need bpffs mounts with `delegate_cmds`, `delegate_maps`, `delegate_progs`, or `delegate_attachs` options and should compare plain and JSON output.
