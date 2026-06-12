# Research: sources/linux/samples/bpf/xdp_sample_user.c

## Purpose
- Shared user-space library for XDP sample applications, handling map setup, XDP attach/detach, signal/timer loops, per-CPU stats collection, rate calculation, and formatted output.

## Important APIs/Data Structures
- `struct record`, `struct map_entry`, `struct stats_record`, `struct sample_output`, and `struct xdp_desc` organize current/previous counter snapshots and attachment state.
- `sample_setup_maps()`, `__sample_init()`, `sample_install_xdp()`, `sample_run()`, `sample_switch_mode()`, and `sample_exit()` are the public helper API.
- `stats_get_*()` functions collect rx, cpumap, redirect, exception, devmap, and error counters.
- `stats_print()` and related calculation helpers convert counter deltas into packet/drop/error rates.
- `get_driver_name()` and `get_mac_addr()` expose interface metadata helpers.

## Control Flow
- Initialization maps BPF maps into internal descriptors, prepares signal/timer fds, and records CPU count and selected stat mask.
- XDP installation attaches a program to an interface, stores previous/current program ids, and records cleanup metadata.
- The run loop polls timer and signal fds, collects current stats, prints rates against the previous snapshot, calls optional post callbacks, and swaps records.
- Exit detaches installed XDP programs, prints summary data, frees mmap/allocated records, and exits with the requested status.

## Dependencies
- Depends on libbpf, libxdp-compatible kernel APIs exposed through libbpf, timerfd/signalfd/poll, netlink/ioctl interface metadata, and shared sample headers.
- Requires BPF maps with names and value layouts expected by the sample mask bits.

## Integration Points
- Used by XDP sample user programs such as `xdp_router_ipv4_user.c` through `xdp_sample_user.h` macros.
- Pairs with `xdp_sample.bpf.c` tracepoint counters and shared map layouts.

## Risks
- The library has many map-name and mask assumptions; adding a new sample counter requires coordinated BPF and user changes.
- Stats are sampled and aggregated, so races with per-CPU updates can cause approximate rates.
- Detach logic must avoid removing a program installed by another process after this sample started.

## Test/Build Signals
- Success is periodic formatted stats output and summary on exit.
- Failures return the defined `EXIT_FAIL_*` codes and print map, attach, allocation, or polling errors.
