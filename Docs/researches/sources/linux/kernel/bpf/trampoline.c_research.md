# Research: sources/linux/kernel/bpf/trampoline.c

## Purpose

`trampoline.c` manages BPF trampolines used for fentry, fexit, fmod_ret, fsession, LSM, and freplace-style program attachment. It allocates executable trampoline images, patches kernel call sites or ftrace direct-call hooks, tracks attached programs, and provides runtime enter/exit helpers for recursion protection, RCU coverage, and statistics.

## Important APIs/Data Structures

- Global lookup tables: `trampoline_key_table` and `trampoline_ip_table`, protected by `trampoline_mutex`.
- `struct bpf_trampoline` stores a key, target IP/function model, flags, current image, ftrace ops, attached program hlist arrays, counts, and optional extension program.
- `struct bpf_tramp_image` owns generated executable memory, ksym metadata, RCU/percpu-ref lifetime state, and image patch locations.
- Core lookup/lifetime APIs: `bpf_trampoline_get()`, `bpf_trampoline_put()`, and internal `bpf_trampoline_lookup()`.
- Attach APIs: `bpf_trampoline_link_prog()`, `bpf_trampoline_unlink_prog()`, and cgroup LSM shim helpers when enabled.
- Image generation/update: `bpf_trampoline_update()`, `bpf_tramp_image_alloc()`, `arch_prepare_bpf_trampoline()`, `arch_bpf_trampoline_size()`, `arch_alloc_bpf_trampoline()`, and `arch_protect_bpf_trampoline()`.
- Runtime helpers: `bpf_trampoline_enter()`, `bpf_trampoline_exit()`, `__bpf_prog_enter*()`, `__bpf_prog_exit*()`, `__bpf_tramp_enter()`, and `__bpf_tramp_exit()`.

## Control Flow

Initialization at `late_initcall(init_trampolines)` sets up both hash tables. `bpf_trampoline_get()` looks up or allocates a trampoline by computed key, initializes direct ftrace ops if needed, and records the target function address/model on first use.

Program linking maps the program attach type to a trampoline slot. Freplace (`BPF_TRAMP_REPLACE`) requires no existing fentry/fexit users, marks the target program extended, and patches the target function directly to jump to the replacement. Other kinds are inserted into per-kind hlists, fsession inserts both fentry and fexit sides, link count limits are enforced, and `bpf_trampoline_update()` regenerates the active image.

`bpf_trampoline_update()` gathers current links, recomputes flags such as call-original, restore-registers, IP argument, shared IP modify, and tail-call context, asks the architecture for image size, allocates executable memory, prepares and protects the image, and then registers, modifies, or unregisters the target call site. Old images are retired through a staged RCU/percpu-ref flow so running trampoline code and original target calls finish before memory is freed.

Runtime enter/exit helper selection depends on whether the program is sleepable, needs recursion checking, or is an LSM cgroup shim. The helpers establish the right RCU flavor, migration disablement, run context, recursion state, and optional runtime statistics updates.

## Dependencies

This file depends on ftrace direct-call support where configured, architecture-specific trampoline generation hooks, BTF function models, perf ksymbol notifications, BPF verifier/program metadata, RCU Tasks Trace, regular RCU, percpu refs, static keys for stats, and LSM/cgroup shim hooks under their configs.

## Integration Points

`syscall.c` creates tracing links that call `bpf_trampoline_link_prog()` and release them through `bpf_trampoline_unlink_prog()`/`bpf_trampoline_put()`. Program load attaches target BTF information that later determines trampoline keys. Architecture code supplies the real implementation of weak arch hooks. Perf and kallsyms integration expose generated trampoline images as BPF symbols.

## Risks

Patch-site transitions are high risk: incorrect handling of ftrace-managed versus direct text-poke targets can leave stale calls or jumps. Image retirement must preserve memory until all possible callers, sleepable programs, and original function invocations have quiesced. Lock ordering between `tr->mutex`, ftrace direct mutexes, and global `trampoline_mutex` is carefully managed; changes can deadlock. Freplace attachment must prevent extension of programs that are tail-call array members to avoid loops. Flag recomputation errors can break ABI-sensitive arch trampoline generation.

## Test/Build Signals

Tests should cover fentry/fexit/fmod_ret/fsession attach and detach, freplace exclusion rules, multiple program link limits, cgroup LSM shim reuse, runtime stats, recursion detection, and link release while target functions are executing. Build signals differ by architecture: without arch trampoline hooks, weak defaults return `-ENOTSUPP`; with dynamic ftrace direct calls, both single global ops and per-trampoline ops configurations need coverage.
