# Research: sources/linux/tools/testing/selftests/bpf/progs/res_spin_lock_fail.c

## Purpose

`res_spin_lock_fail.c` is a resilient spin lock verifier coverage file in the BPF selftests. It builds BPF bytecode for `.data.A`, `.data.B`, `?tc`, `.data.OO1`, `.data.OO2` and uses `BPF_MAP_TYPE_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `.data.A`, `.data.B`, `?tc`, `.data.OO1`, `.data.OO2`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`.
- Callable/program entry points: `res_spin_lock_arg`, `res_spin_lock_AA`, `res_spin_lock_cond_AA`, `res_spin_lock_mismatch_1`, `res_spin_lock_mismatch_2`, `res_spin_lock_irq_mismatch_1`, `res_spin_lock_irq_mismatch_2`, `res_spin_lock_ooo`, `res_spin_lock_ooo_irq`, `res_spin_lock_ooo_unlock`, `res_spin_lock_bad_off`, `res_spin_lock_var_off`, plus 2 more.
- Local types: `arr_elem`, `bpf_spin_lock`, `bpf_res_spin_lock`.
- Observable globals: `value`.

## Control Flow

At runtime the loader attaches the program sections (`.data.A`, `.data.B`, `?tc`, `.data.OO1`, `.data.OO2`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_map_lookup_elem`, `bpf_res_spin_lock`, `bpf_core_cast`, `bpf_res_spin_unlock`, `bpf_local_irq_save`, `bpf_res_spin_unlock_irqrestore`, `bpf_res_spin_lock_irqsave`, `bpf_throw`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_map_lookup_elem`, `bpf_res_spin_lock`, `bpf_core_cast`, `bpf_res_spin_unlock`, `bpf_local_irq_save`, `bpf_res_spin_unlock_irqrestore`, `bpf_res_spin_lock_irqsave`, `bpf_throw`, `bpf_assert_range`, `bpf_obj_new`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`.data.A`, `.data.B`, `?tc`, `.data.OO1`, `.data.OO2`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.
- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
