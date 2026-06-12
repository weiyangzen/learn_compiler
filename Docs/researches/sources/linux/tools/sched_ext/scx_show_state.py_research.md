# Research: sources/linux/tools/sched_ext/scx_show_state.py

## Purpose

`scx_show_state.py` is a drgn helper that prints the current kernel sched_ext state from live kernel symbols. It is an inspection tool for debugging whether sched_ext is enabled, switching, aborting, or rejecting tasks.

## Important APIs/Data Structures

`prog[...]` accesses kernel symbols through drgn. `read_int()`, `read_atomic()`, and `read_static_key()` normalize kernel scalar, atomic, and static-key reads. `state_str()` indexes `scx_enable_state_str` to convert the enable-state numeric value to text. Reported symbols include `scx_root`, `__scx_enabled`, `scx_switching_all`, `__scx_switched_all`, `scx_enable_state_var`, `scx_aborting`, `scx_bypass_depth`, `scx_nr_rejected`, and `scx_enable_seq`.

## Control Flow

The script defines access helpers, reads the root sched_ext object and enable state, then prints one line per important state value. If `scx_root` is non-null, it also prints the active ops name.

## Dependencies

The script depends on drgn, a running kernel or dump with sched_ext symbols, and Python access to the `prog` global provided by drgn. It assumes the kernel exposes the listed symbol names and structure paths.

## Integration Points

It complements sched_ext sample loaders by showing kernel-global state after a scheduler attaches, exits, or aborts. It can be run against the same kernel that runs `scx_simple`, `scx_sdt`, or `scx_userland`.

## Risks

Kernel symbol or structure layout drift can break field accesses. The helper is read-only but requires enough privilege and debug information for drgn. It reports a snapshot, so rapidly changing state can be stale immediately after printing.

## Test/Build Signals

There is no build step. Execution success is indicated by a complete state dump. Failures usually appear as drgn symbol lookup or attribute errors, indicating kernel/version mismatch or missing debug data.
