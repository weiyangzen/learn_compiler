# Research: sources/linux/samples/bpf/spintest.bpf.c

## Purpose
Stress-tests BPF map and stack helpers from kprobes on spinlock-related functions and selected BPF hash-map internals.

## Important APIs/Data Structures
Defines hash map `my_map`, percpu hash map `my_map2`, stack trace map `stackmap`, and macro `PROG(foo)` that generates probe bodies. Sections include `kprobe.multi/spin_*lock*`, `kprobe.multi/*_spin_on_owner`, `kprobe.multi/_raw_spin_*lock*`, and kprobes on hash map internals.

## Control Flow
Each generated probe records the current instruction pointer, looks it up, updates regular and percpu maps, deletes from the percpu map, records a stack id, and returns.

## Dependencies
Depends on kprobe.multi support, BPF stack maps, BPF tracing macros, and target kernel symbols matching the section patterns.

## Integration Points
Loaded by `spintest_user.c`, which attaches all programs and resolves `my_map` addresses back to symbols.

## Risks
Kprobing broad spinlock patterns can be invasive and may hit hot paths. Probing BPF map internals while performing map operations is intentionally stressful and may expose recursion restrictions or attach failures on some kernels.

## Test/Build Signals
Successful load/attach and `spintest_user` printing probed function names indicate the sample is operating.
