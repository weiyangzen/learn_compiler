# Research: sources/linux/samples/bpf/fds_example.c

## Purpose
Demonstrates pinning and retrieving BPF maps and programs through bpffs, then optionally using map key/value operations or attaching a retrieved program to a socket.

## Important APIs/Data Structures
Defines flag bits `BPF_F_PIN`, `BPF_F_GET`, `BPF_F_KEY`, `BPF_F_VAL`, modes `BPF_M_MAP` and `BPF_M_PROG`, global verifier log buffer, and helpers `bpf_prog_create`, `bpf_do_map`, `bpf_do_prog`, and `usage`.

## Control Flow
`main` parses `-F`, `-P`, `-G`, `-m`, `-k`, `-v`, `-p`, and `-o`. Map mode creates or gets an array map, pins or reads it, and optionally updates/looks up a key. Program mode creates or gets a program, pins or retrieves it, opens raw loopback socket, and attaches the program.

## Dependencies
Depends on libbpf, Linux BPF syscalls, bpffs pin path, `bpf_insn.h`, `sock_example.h`, `bpf_util.h`, and raw socket privileges.

## Integration Points
Built as `fds_example` in the BPF samples; exercises `bpf_obj_pin`/`bpf_obj_get` and can load external object files through libbpf.

## Risks
The sample relies heavily on `assert`, leaks fds intentionally until process exit, and does not validate conflicting pin/get flags. Raw socket attachment requires privileges and loopback availability.

## Test/Build Signals
Successful runs print created/get fd values and pin/map/socket attachment results. Verifier logs are available when loading the built-in minimal socket filter fails.
