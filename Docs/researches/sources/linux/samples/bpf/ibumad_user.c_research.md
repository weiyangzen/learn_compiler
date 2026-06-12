# Research: sources/linux/samples/bpf/ibumad_user.c

## Purpose
Loads the ib_umad BPF tracepoint sample and prints read/write MAD counts by management class.

## Important APIs/Data Structures
Uses `tp_links[3]`, `obj`, `map_fd[2]`, and `tp_cnt`. Helpers are `dump_counts`, `dump_all_counts`, `dump_exit`, and `usage`.

## Control Flow
`main` parses optional delay, installs signal handlers, opens `<argv0>_kern.o`, loads it, finds `read_count` and `write_count`, attaches every program, then sleeps and dumps counts repeatedly. Signal handlers dump once and detach/close.

## Dependencies
Depends on libbpf, paired `ibumad_kern.o`, ib_umad tracepoints, and permissions to attach BPF programs.

## Integration Points
Pairs with `ibumad_kern.c` and is built as the `ibumad` sample.

## Risks
Delay validation checks an unsigned long against `< 0`, which is ineffective. `tp_links` has fixed capacity three and assumes the object contains exactly three programs. The usage string mentions IP addresses though the sample counts MAD classes.

## Test/Build Signals
Runtime should print nonzero class counts when ib_umad activity is present. Attach/load/map lookup errors are explicitly printed.
