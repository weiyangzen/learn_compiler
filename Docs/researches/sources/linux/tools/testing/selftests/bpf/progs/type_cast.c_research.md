# Research: sources/linux/tools/testing/selftests/bpf/progs/type_cast.c

## Purpose
This selftest validates BPF type-casting kfuncs and context conversions. It checks metadata access through XDP/TC contexts, trusted kernel task casting, and tracepoint context casting.

## Important APIs and Data Structures
Globals `ifindex` and `ingress_ifindex` expose context metadata. `enter_id` is a task-storage map. Important APIs include `bpf_cast_to_kern_ctx`, `bpf_core_cast`, `bpf_get_current_task_btf`, and `bpf_task_storage_get`.

## Control Flow
The XDP and TC programs cast program contexts and record interface fields. The tp_btf program obtains the current task and accesses task storage after type-safe casting. The tracepoint program tests casting a generic trace context to a u64-compatible kernel context.

## Dependencies
The file depends on BTF, CO-RE helpers, BPF kfunc declarations, and support for optional XDP/TC/tp_btf/tracepoint attachment sections.

## Integration Points
Userspace loads selected optional programs and inspects globals or task-storage effects. The program integrates with verifier rules for trusted and untrusted pointer casts.

## Risks
Type names and context layouts are BTF-sensitive. Incorrect casts may fail verification rather than producing runtime errors.

## Test/Build Signals
The expected signal is successful verifier acceptance of the valid casts and sensible recorded metadata values after execution.
