# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_kprobe.c

## Purpose
Registers a kprobe on `cmdline_proc_show` to test interaction between kprobes and livepatching the same function.

## Important APIs/Data Structures
Uses module parameter `has_post_handler`, `struct kprobe kp`, optional `post_handler`, `register_kprobe`, and `unregister_kprobe`.

## Control Flow
Init optionally assigns a post-handler and registers the kprobe. Exit unregisters it.

## Dependencies
Depends on kprobes, target symbol `cmdline_proc_show`, and module infrastructure.

## Integration Points
Used by `test-kprobe.sh` with `test_klp_livepatch` to create or avoid IPMODIFY conflicts.

## Risks
If the target symbol is unavailable or kprobes-on-ftrace is disabled, the shell test skips or fails. Post-handler conflict behavior is kernel-core dependent.

## Test/Build Signals
Success is module load/unload around expected livepatch failure or success scenarios.
