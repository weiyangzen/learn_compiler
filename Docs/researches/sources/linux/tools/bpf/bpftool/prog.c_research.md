# Research: sources/linux/tools/bpf/bpftool/prog.c

## Purpose
`prog.c` is the main implementation of `bpftool prog`. It shows program metadata, dumps translated or JITed instructions, pins, attaches/detaches, runs test executions, loads ELF objects, generates loaders, profiles programs, and handles command help.

## Important APIs/Data Structures
Important local types include `enum dump_mode`, `struct map_replace`, `enum prog_tracelog_mode`, and `struct profile_metric`. It uses `struct bpf_prog_info`, `bpf_prog_get_fd_by_id()`, `bpf_obj_get_info_by_fd()`, `bpf_prog_test_run_opts()`, libbpf object/program/map APIs, BTF helpers, skeleton internals, perf event APIs, and the generated profiler skeleton.

## Control Flow
`do_prog()` dispatches to subcommands. Show/list resolves target programs or iterates IDs and prints metadata, maps, BTF, metadata maps, run time, memlock, and optional PID refs. Dump parses mode and options, fetches xlated/JITed images, and delegates formatting to `xlated_dumper.c` or graph output. Run loads data/context from files or stdin, executes a program with repeat and batch options, and writes output files. Load/loadall parse libbpf object options, map replacements, pins, attach options, verifier logs, and optional signing/session-key inputs. Profile parses metrics, loads a profiler skeleton, opens perf events per CPU and metric, attaches fentry/fexit to the target, then prints accumulated readings until duration or signal exit.

## Dependencies
The file depends heavily on libbpf, BTF, Linux perf events, keyctl support for signing/session keys, bpftool `cfg.h` and `main.h`, `xlated_dumper.h`, and `profiler.skel.h`.

## Integration Points
It is the central program-object command and calls helper modules for instruction dumps, trace logs, signing, PID references, map parsing, and global command dispatch.

## Risks
The file spans many kernel feature levels, so error paths must distinguish unsupported features from real failures. Load and run paths handle fds, temporary buffers, stdin ownership, and map replacement ordering. Profile depends on fentry/fexit and perf event availability. Output compatibility is important for scripts using JSON mode.

## Test/Build Signals
Build requires libbpf, generated skeletons unless disabled, and kernel UAPI headers. Runtime validation needs a matrix of `prog show`, `dump xlated/jited`, `run`, `load`, `loadall`, `attach`, `tracelog`, `profile`, and JSON output on kernels with matching BPF capabilities.
