# Research: sources/linux/samples/bpf/test_map_in_map_user.c

## Purpose
- User-space driver for the map-in-map BPF sample that loads the object, populates inner and outer maps, triggers `connect()`, and validates map IDs and lookup results.

## Important APIs/Data Structures
- `map_fd[7]` indexes named maps through macros such as `PORT_A`, `PORT_H`, `REG_RESULT_H`, and outer test maps.
- `check_map_id()` compares an inner map's id with the id stored in an outer map entry.
- `populate_map()` writes test port keys and magic values into inner maps.
- `test_map_in_map()` runs the trigger and validates result maps for each named case.
- `main()` opens, loads, attaches, and destroys the BPF object through libbpf.

## Control Flow
- After load, the program captures map fds, populates array/hash inner maps, and updates outer maps with inner map fds.
- It verifies that outer maps point to the intended inner map IDs.
- It triggers the BPF program with a local `connect()` attempt and then reads result maps to compare expected magic values.

## Dependencies
- Depends on libbpf, generated object loading conventions, socket syscalls, and kernel map-in-map support.
- Requires the matching `test_map_in_map.bpf.o` object built from the BPF source.

## Integration Points
- Provides the control plane and assertions for `test_map_in_map.bpf.c`.
- Map names and test case ordering must match the BPF object's maps.

## Risks
- A failed `connect()` may still be adequate to trigger the syscall hook, so socket errno must not be mistaken for test failure unless the code asserts it.
- Map fd indexing is positional and easy to break if object maps are renamed or reordered without updating the user program.

## Test/Build Signals
- Passing signal is all assertions completing and the program returning 0.
- Failure generally appears as assertion aborts around map IDs, updates, or result values.
