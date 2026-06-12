# Research: sources/linux/samples/bpf/sockex2_user.c

## Purpose
Loads the sockex2 flow-dissector socket filter and prints destination IP packet/byte counters.

## Important APIs/Data Structures
Defines userspace `struct pair`, uses libbpf object/program/map fds, `open_raw_sock`, and map iteration through `bpf_map_get_next_key`.

## Control Flow
`main` opens and loads `<argv0>_kern.o` as a socket filter, finds `hash_map`, attaches to loopback raw socket, starts ping, then iterates and prints map entries once per second for five seconds.

## Dependencies
Depends on libbpf, raw socket privileges, loopback, ping, and paired BPF object.

## Integration Points
Pairs with `sockex2_kern.c`.

## Risks
Initial map iteration starts with key `0`, which skips a real key `0` under standard next-key semantics. Uses `assert` for attach and does not explicitly close resources.

## Test/Build Signals
Expected output includes `ip <addr> bytes <n> packets <n>` lines during generated traffic.
