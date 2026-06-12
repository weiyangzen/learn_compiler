# Research: sources/linux/arch/riscv/kernel/perf_callchain.c

## Purpose
Supplies the RISC-V perf callchain collection hooks for user and kernel sampling.

## Important APIs/Data Structures
- `perf_callchain_user()`.
- `perf_callchain_kernel()`.
- Internal callback `fill_callchain()` that forwards PCs to `perf_callchain_store()`.

## Control Flow
For both user and kernel paths, the code first bails out when perf is sampling guest state. Otherwise the user path walks user stack frames with `arch_stack_walk_user()`, while the kernel path walks kernel frames with `walk_stackframe()`, storing each PC until the perf callchain buffer is full.

## Dependencies
Depends on generic perf sampling structures and the architecture stack walking helpers.

## Integration Points
Hooks into perf’s `PERF_SAMPLE_CALLCHAIN` collection path for RISC-V. User-space usefulness depends on frame-pointer-friendly binaries and libc.

## Risks
- Guest callchains are explicitly unsupported.
- User callchains depend on frame pointers being preserved; otherwise samples degrade.

## Test/Build Signals
- The comments document the expected `perf record/report --call-graph fp` validation workflow.
