# Research: sources/linux/drivers/hv/hv_debugfs.c

## Purpose
`hv_debugfs.c` provides debugfs controls for VMBus fuzz/testing delays. It creates a `hyperv` debugfs root, per-device directories, a fuzz state toggle, and delay files that can inject microsecond delays into VMBus interrupt or message handling paths.

## Important APIs/Data Structures
- `hv_debug_root` is the top-level debugfs dentry.
- `hv_debugfs_delay_fops` exposes bounded `u32` delay values, rejecting values above 1000.
- `hv_debugfs_state_fops` exposes a boolean fuzz-testing enable flag.
- `hv_debug_add_dev_dir()` creates per-device entries.
- `hv_debug_rm_dev_dir()` and `hv_debug_rm_all_dir()` remove debugfs state.
- `hv_debug_delay_test()` applies the configured delay to a channel or its primary channel.
- `hv_debug_init()` creates the `hyperv` root directory.

## Control Flow
During device setup, `hv_debug_add_dev_dir()` creates `hyperv/<device>/`, records the directory in `dev->debug_dir`, adds `fuzz_test_state`, creates a `delay/` subdirectory, and adds `fuzz_test_buffer_interrupt_delay` plus `fuzz_test_message_delay`. Runtime VMBus paths call `hv_debug_delay_test(channel, delay_type)`, which resolves sub-channels to their primary channel, checks `fuzz_testing_state`, and runs `udelay()` for the selected delay field.

## Dependencies
The file depends on debugfs, Linux delay helpers, `struct hv_device`, `struct vmbus_channel`, and VMBus-private definitions from `hyperv_vmbus.h`.

## Integration Points
`connection.c` calls `hv_debug_delay_test()` from `vmbus_on_event()` for interrupt-delay testing. Message delay integration is available through the same helper and channel fields. VMBus device creation/removal paths are expected to call add/remove helpers so each device has matching debugfs state.

## Risks
Delays are active in interrupt/tasklet-adjacent channel handling paths, so even bounded values can perturb timing and expose races. Debugfs creation errors are propagated for some entries but partial directory creation may leave state until recursive removal. `hv_debug_rm_dev_dir()` assumes `dev->debug_dir` was set when the root exists.

## Test/Build Signals
Signals include presence of `/sys/kernel/debug/hyperv/<device>/fuzz_test_state`, delay file read/write behavior, rejection of delay values above 1000, successful recursive removal on device teardown, and observable callback latency when fuzz state is enabled.
