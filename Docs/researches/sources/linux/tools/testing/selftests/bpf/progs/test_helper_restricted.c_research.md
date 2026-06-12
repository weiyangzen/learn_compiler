# Research: sources/linux/tools/testing/selftests/bpf/progs/test_helper_restricted.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_helper_restricted.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `raw_tp_timer@?raw_tp/sys_enter`, `tp_timer@?tp/syscalls/sys_enter_nanosleep`, `kprobe_timer@?kprobe`, `perf_event_timer@?perf_event`, `raw_tp_spin_lock@?raw_tp/sys_enter`, `tp_spin_lock@?tp/syscalls/sys_enter_nanosleep`, `kprobe_spin_lock@?kprobe`, `perf_event_spin_lock@?perf_event`; maps `timers` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value struct timer); `locks` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value struct lock); data types `struct timer`, `struct bpf_timer`, `struct lock`, `struct bpf_spin_lock`. The program contexts covered are kprobe context, perf event context.

## Control Flow

Control enters through `raw_tp_timer` attached at `?raw_tp/sys_enter`; `tp_timer` attached at `?tp/syscalls/sys_enter_nanosleep`; `kprobe_timer` attached at `?kprobe`; `perf_event_timer` attached at `?perf_event`; `raw_tp_spin_lock` attached at `?raw_tp/sys_enter`; `tp_spin_lock` attached at `?tp/syscalls/sys_enter_nanosleep`; `kprobe_spin_lock` attached at `?kprobe`; `perf_event_spin_lock` attached at `?perf_event`. The entry points delegate to local helpers such as `timer_cb`, `timer_work`, `spin_lock_work` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<time.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_lookup_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`, `bpf_timer_cancel`, `bpf_spin_lock`, `bpf_spin_unlock`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `timers`, `locks`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?raw_tp/sys_enter`, `?tp/syscalls/sys_enter_nanosleep`, `?kprobe`, `?perf_event`, `?raw_tp/sys_enter`, `?tp/syscalls/sys_enter_nanosleep`, `?kprobe`, `?perf_event`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
