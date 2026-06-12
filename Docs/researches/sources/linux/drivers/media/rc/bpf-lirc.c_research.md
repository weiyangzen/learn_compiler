# Research: sources/linux/drivers/media/rc/bpf-lirc.c

## Purpose
This file implements eBPF attachment support for LIRC mode2 raw IR devices, allowing BPF programs to decode raw IR samples into rc-core events.

## Important APIs/Data Structures
It defines `lirc_mode2_prog_ops` and `lirc_mode2_verifier_ops` for `BPF_PROG_TYPE_LIRC_MODE2`. Helper prototypes expose `bpf_rc_repeat`, `bpf_rc_keydown`, and `bpf_rc_pointer_rel`, plus selected map/time/tail-call/random/trace helpers. Attached programs are stored in `ir_raw_event_ctrl->progs` as a `bpf_prog_array` with `BPF_MAX_PROGS` set to 64.

## Control Flow
Attach validates that the target rc device is raw IR, locks `ir_raw_handler_lock`, copies the old program array with the new program appended, and RCU-publishes it. Detach removes a program, drops its reference, and publishes the replacement array. `lirc_bpf_run` writes the current sample into `raw->bpf_sample` and runs all attached programs under RCU. Query reports attached program count and IDs to user space.

## Dependencies
The file depends on BPF core/verifier APIs, rc-core private raw-event structures, RCU, mutex locking, and user-copy helpers.

## Integration Points
It is built into `rc-core` when `CONFIG_BPF_LIRC_MODE2` is enabled. It integrates with raw IR receive paths that call `lirc_bpf_run` and with `bpf(2)` attach/detach/query commands.

## Risks
The verifier permits only a single read-only `u32` context field, so helper ABI changes must be coordinated. Reference counting around detach/free is sensitive. Attach requires raw IR devices only; wrong target validation would expose helpers to unsupported devices.

## Test/Build Signals
Build requires `BPF_SYSCALL`, built-in `RC_CORE`, and `LIRC`. Runtime signals include successful BPF attach/query/detach, helper-generated rc events, and no leaks when raw handlers free attached arrays.
