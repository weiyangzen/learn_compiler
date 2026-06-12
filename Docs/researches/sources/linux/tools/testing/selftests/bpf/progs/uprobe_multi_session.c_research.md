# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_session.c

## Purpose
This program validates uprobe session semantics, including entry/return discrimination and sleepable session probes. It records which wildcard-matched function fired and whether execution is on entry or return.

## Important APIs and Data Structures
Globals store expected function addresses, result slots, sleepable-copy result, a user pointer, and pid. Helpers include `bpf_session_is_return`, `bpf_get_func_ip`, `bpf_get_current_pid_tgid`, `bpf_copy_from_user`, and `bpf_strncmp`.

## Control Flow
The shared `uprobe_multi_check` filters by pid, checks whether the callback is entry or return, matches the function IP against configured addresses, and records results. The sleepable section additionally verifies user memory copying before recording.

## Dependencies
It depends on session-capable uprobe attachment, BTF register context definitions, and sleepable BPF helper availability.

## Integration Points
Userspace fills address and pid globals, attaches wildcard session probes to `/proc/self/exe`, invokes matching functions, and inspects result arrays.

## Risks
Wrong function addresses or pid setup cause false negatives. Sleepable behavior depends on using the `.s` section and a valid user pointer.

## Test/Build Signals
Expected signals are successful attach and distinct entry/return result updates for the matched functions.
