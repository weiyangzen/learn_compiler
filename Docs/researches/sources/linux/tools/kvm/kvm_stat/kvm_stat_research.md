# Research: sources/linux/tools/kvm/kvm_stat/kvm_stat

## Purpose
`kvm_stat` is a Python top-like, batch, or logging utility that reports KVM VM statistics from debugfs counters and perf tracepoints.

## Important APIs/Data Structures
Architecture classes select perf syscall/ioctl numbers and exit-reason mappings. `perf_event_attr` mirrors the subset needed for tracepoint counters. `Group` and `Event` manage perf event groups and file descriptors. `TracepointProvider` reads KVM tracepoints through `perf_event_open`; `DebugfsProvider` reads KVM debugfs files. `Stats` aggregates provider values into `EventStat(value, delta)`. `Tui` renders curses UI and handles filtering, sorting, guest selection, and reset commands. `StdFormat` and `CSVFormat` implement log output.

## Control Flow
`main()` discovers debugfs paths, parses options, checks access, creates `Stats`, then chooses field-help, logging, curses UI, or one-shot batch mode. Providers collect raw counters, `Stats.get()` computes deltas, and output modes format the current snapshot. Interactive mode loops with curses half-delay and updates filters or pid selection based on key commands.

## Dependencies
The script uses Python standard modules including `curses`, `ctypes`, `fcntl`, `resource`, `struct`, `subprocess`, and `argparse`. Runtime dependencies include mounted debugfs, KVM debugfs entries, tracing events, `/proc`, perf permissions, and sometimes `CAP_SYS_RESOURCE`.

## Integration Points
It integrates with KVM tracepoints under debugfs tracing, KVM debugfs stat files, QEMU process naming conventions, Linux perf event ABI, and the accompanying Makefile/manpage.

## Risks
Hard-coded architecture syscall numbers and ioctl values can drift. Tracepoint availability and debugfs mount layout vary by kernel. The script may need high file descriptor limits because it opens event groups per CPU/thread and field. Guest-name detection is fuzzy and tied to QEMU command-line conventions.

## Test/Build Signals
Syntax can be checked with Python compilation. Runtime signals include `kvm_stat -f help`, one-shot mode, debugfs-only mode, tracepoint mode, pid/guest filtering, and logging/CSV output on a host with KVM and readable tracing/debugfs.
