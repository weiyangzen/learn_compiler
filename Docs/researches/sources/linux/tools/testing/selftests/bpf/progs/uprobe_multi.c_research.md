# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi.c

## Purpose
This program validates uprobe.multi, uretprobe.multi, sleepable variants, attach cookies, function IP reporting, PID filtering, and USDT handling against functions in `/proc/self/exe`.

## Important APIs and Data Structures
Global arrays and counters store per-function hit results, return results, sleepable-copy results, and USDT observations. Helpers include `bpf_get_current_pid_tgid`, `bpf_get_func_ip`, `bpf_get_attach_cookie`, `bpf_copy_from_user`, and `bpf_strncmp`.

## Control Flow
Shared `uprobe_multi_check` filters by configured pid, matches function IPs/cookies, and records entry or return hits. Entry and return sections call this helper for normal and sleepable variants. Sleepable programs additionally verify `bpf_copy_from_user`. USDT programs record probe hits and extra argument behavior.

## Dependencies
The source depends on `vmlinux.h`, BPF tracing macros, and `bpf/usdt.bpf.h`. It requires kernel support for multi-uprobe and USDT attachments.

## Integration Points
Userspace sets expected addresses, pid, and user pointer globals, attaches wildcard multi-uprobes to `/proc/self/exe`, invokes target functions, and reads result globals.

## Risks
Symbol matching, cookies, and function IPs are sensitive to executable layout and attachment resolution. Sleepable copy tests require a valid configured user pointer.

## Test/Build Signals
Expected signals are successful attach and recorded hits for targeted functions, including return-side and sleepable-copy observations.
