# Research: sources/linux/tools/testing/selftests/livepatch/test-kprobe.sh

## Purpose
Checks livepatch conflicts with kprobes on the same target function, especially when a kprobe post-handler consumes IPMODIFY capacity.

## Important APIs/Data Structures
Uses `test_klp_kprobe`, `test_klp_livepatch`, kprobes sysfs enablement, `/proc/kallsyms`, and harness module helpers.

## Control Flow
The script skips unless `kprobe_ftrace_ops` is available. It loads a kprobe with a post-handler and expects livepatch load failure, then repeats without a post-handler and expects livepatch success.

## Dependencies
Depends on `CONFIG_KPROBES_ON_FTRACE`, kprobes sysfs, ftrace/livepatch support, and the two test modules.

## Integration Points
Targets the same `cmdline_proc_show` function as `test_klp_livepatch.c`, using `test_klp_kprobe.c` to create the conflict.

## Risks
Architecture/configuration differences can skip or change conflict behavior. Exact dmesg failure text is required.

## Test/Build Signals
Success is one expected `Device or resource busy` livepatch load failure with post-handler and one successful livepatch load without post-handler.
