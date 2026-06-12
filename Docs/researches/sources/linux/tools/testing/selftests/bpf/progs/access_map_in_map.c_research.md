# Research: sources/linux/tools/testing/selftests/bpf/progs/access_map_in_map.c

## Purpose
Provides BPF programs that repeatedly access inner maps through array-of-maps and hash-of-maps containers while userspace can replace inner maps, covering sleepable and non-sleepable attach types.

## Important APIs/Data Structures
Defines `inner_map_type`, `outer_array_map`, `outer_htab_map`, global `tgid`, and helper `acc_map_in_map`. Uses `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_get_current_pid_tgid`, kprobe sections, and sleepable fentry sections.

## Control Flow
Each exported program checks the current tgid through `acc_map_in_map()`, probes a missing inner key, finds key zero, then loops up to 2048 updates into the old inner map to race or observe replacement behavior.

## Dependencies
Depends on `linux/bpf.h`, `time.h`, `bpf_helpers.h`, `bpf_misc.h`, and syscall symbol prefix macros.

## Integration Points
Integrates map-in-map access with kprobe and sleepable fentry attach contexts for the selftests that exercise map replacement safety.

## Risks
The loop is intentionally long and verifier bounded-loop behavior matters. The programs are gated by `tgid`, so userspace must set it correctly to trigger work.

## Test/Build Signals
Build success requires valid map-in-map definitions and attach sections. Runtime success is observed by the paired userspace test through no verifier/runtime failures while replacing or accessing inner maps.
