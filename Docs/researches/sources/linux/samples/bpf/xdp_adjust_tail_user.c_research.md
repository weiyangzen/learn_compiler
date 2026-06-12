# Research: sources/linux/samples/bpf/xdp_adjust_tail_user.c

## Purpose
- User-space loader for the XDP adjust-tail ICMP sample, attaching it to an interface, configuring maximum packet size, and polling ICMP counters.

## Important APIs/Data Structures
- `int_exit()` detaches XDP on signal using stored `ifindex`, `xdp_flags`, and `prog_id`.
- `poll_stats()` reads per-CPU counter values from the `icmpcnt` map and prints periodic totals.
- `main()` parses interface, mode, force, timeout, and packet-size options, loads the BPF object, updates globals, attaches XDP, and polls.

## Control Flow
- The program chooses native/generic XDP flags, opens/loads the object, optionally sets `max_pcktsz`, and attaches the `xdp_icmp` program.
- It records the attached program id to avoid detaching a different program, then loops printing stats until interrupted or timeout.
- Signal handling removes the XDP program before exit.

## Dependencies
- Depends on libbpf, net ifindex lookup, XDP attach APIs, and the `xdp_adjust_tail_kern.o` object.
- Requires root privileges and an interface that supports the selected XDP mode.

## Integration Points
- User-space half of `xdp_adjust_tail_kern.c`.
- Reads the kernel program's counter map and configures its global packet-size threshold.

## Risks
- Incorrect force/update flags can fail to attach or replace an existing XDP program unexpectedly.
- Counter polling aggregates per-CPU data and can race with updates, which is acceptable for sample statistics.

## Test/Build Signals
- Success is attachment followed by periodic ICMP count output.
- Exit cleanup should remove the XDP program unless attachment failed before `prog_id` was captured.
