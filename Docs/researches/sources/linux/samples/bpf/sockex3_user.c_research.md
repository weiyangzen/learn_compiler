# Research: sources/linux/samples/bpf/sockex3_user.c

## Purpose
Loads the sockex3 tail-call parser, attaches its `main_prog` to loopback, generates traffic, and prints per-flow counters.

## Important APIs/Data Structures
Defines userspace copies of `struct flow_key_record` and `struct pair`, uses `hash_map_fd`, `main_prog_fd`, libbpf program iteration, and `open_raw_sock`.

## Control Flow
`main` opens `<argv0>_kern.o`, loads all programs/maps, finds `hash_map` and `main_prog`, attaches the main program to a raw loopback socket, starts ping if an argument is present or netperf otherwise, and prints flow entries for five seconds.

## Dependencies
Depends on libbpf, raw sockets, loopback, ping or netperf, and the paired sockex3 BPF object.

## Integration Points
Pairs with `sockex3_kern.c` and demonstrates userspace handling for multi-program BPF objects.

## Risks
`setsockopt` passes `sizeof(__u32)` instead of `sizeof(main_prog_fd)` but both are typically four bytes. `inet_ntoa` is used twice in one `printf`, which can reuse static storage and print duplicated addresses depending on evaluation behavior.

## Test/Build Signals
Expected output lists `src.port -> dst.port` flow rows with bytes and packets.
