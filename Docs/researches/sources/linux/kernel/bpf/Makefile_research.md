# Research: sources/linux/kernel/bpf/Makefile

## Purpose
This Makefile selects BPF subsystem objects based on kernel configuration, applies BPF-specific compiler flags, and gates optional networking, cgroup, perf, LSM, arena, crypto, preload, BTF, and DMA-buffer components.

## Important APIs/Data Structures
- `obj-y := core.o` always builds the core interpreter.
- `CFLAGS_core.o` disables override-init warnings and may disable GCC GCSE on x86 when the interpreter is present.
- `obj-$(CONFIG_BPF_SYSCALL)` groups syscall, verifier, map, iterator, BTF, relocation, and helper objects.
- Conditional `ifeq` blocks include arena/range tree for MMU+64-bit, networking maps for `CONFIG_NET`, stack maps for perf, cgroup storage for cgroups, and BTF sysfs for sysfs+BTF.
- `CFLAGS_REMOVE_*` disables ftrace instrumentation for several low-level BPF allocator/list/ringbuffer objects.

## Control Flow
Kbuild expands `obj-*` variables according to the active `.config`. `core.o` is unconditional; most BPF subsystem implementation files require `CONFIG_BPF_SYSCALL`. Additional object groups are appended only inside matching config conditionals.

## Dependencies
- Mirrors `Kconfig` feature symbols such as `CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_BPF_LSM`, `CONFIG_CGROUPS`, `CONFIG_NET`, `CONFIG_PERF_EVENTS`, `CONFIG_SYSFS`, `CONFIG_DEBUG_INFO_BTF`, `CONFIG_CRYPTO`, and `CONFIG_DMA_SHARED_BUFFER`.
- Depends on compiler identity flags for the `-fno-gcse` workaround.

## Integration Points
- Compiles all source files in this subset except non-BPF kernel files.
- Orders `bpf_lsm_proto.o` before `bpf_lsm.o` to influence BTF prototype deduplication.
- Includes `arena.o` only when both MMU and 64-bit support are enabled.

## Risks
- Object ordering matters for BTF generation in the BPF LSM block.
- Conditional coverage must match APIs used by files; for example cgroup storage requires cgroup support, and arena requires MMU/64-bit assumptions.
- Low-level objects with `CFLAGS_REMOVE_*` are sensitive to tracing instrumentation.

## Test/Build Signals
- Build matrix should include BPF syscall on/off, JIT on/off, BPF LSM, networking off, cgroups off, perf off, and MMU/64-bit arena coverage.
- A successful `kernel/bpf/` build with BTF enabled is a key integration signal because object ordering comments explicitly target pahole/BTF behavior.
