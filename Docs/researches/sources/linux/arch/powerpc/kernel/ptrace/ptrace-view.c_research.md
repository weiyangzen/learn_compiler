# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-view.c

## Purpose
`ptrace-view.c` is the central PowerPC ptrace register-view layer. It maps symbolic register names to offsets, implements generic register get/set helpers, and constructs the native and compat `user_regset_view` tables that define the ptrace/ELF register ABI.

## Important APIs/Data Structures
- Register-name map: `struct pt_regs_offset regoffset_table[]`, `regs_query_register_offset()`, and `regs_query_register_name()`.
- Legacy register accessors: `ptrace_get_reg()` and `ptrace_put_reg()`.
- GPR regset handlers: `gpr_get()` / `gpr_set()` and compat helpers `gpr32_get_common()`, `gpr32_set_common()`, `gpr32_get()`, `gpr32_set()`.
- Optional special-regset handlers: `ppr_*`, `dscr_*`, `tar_*`, `ebb_*`, `pmu_*`, `dexcr_*`, `hashkeyr_*`, `pkey_*`.
- Regset tables: `native_regsets[]`, `compat_regsets[]`, `user_ppc_native_view`, `user_ppc_compat_view`, and `task_user_regset_view()`.

## Control Flow
- Register-name queries linearly scan `regoffset_table`.
- `ptrace_get_reg()` special-cases MSR, DSCR, and PPC64 `SOFTE`, then reads from `task->thread.regs` within bounds using `array_index_nospec()`.
- `ptrace_put_reg()` similarly special-cases MSR, trap, and DSCR before allowing writes only up to `PT_MAX_PUT_REG`.
- `gpr_get()` copies `user_pt_regs`, then overwrites the user-visible MSR and PPC64 SOFTE fields and zero-fills the tail up to `ELF_NGREG`.
- `gpr_set()` copies writable ranges in segments, handling MSR and trap through dedicated setters and ignoring reserved holes.
- Optional regset handlers expose arch-specific thread fields when corresponding CPU features or kernel options are enabled.
- `task_user_regset_view()` selects the compat view for 32-bit tasks under `CONFIG_COMPAT`; otherwise it returns the native view.

## Dependencies
- Depends on the backend accessor functions declared in `ptrace-decl.h` for FPR, VMX, VSX, SPE, TM, and debug-related state.
- Uses security hardening via `array_index_nospec()`.
- CPU-feature-dependent paths rely on helpers like `cpu_has_feature()` and `arch_pkeys_enabled()`.

## Integration Points
- `ptrace.c` routes high-level requests into these regsets through `copy_regset_to_user()` and `copy_regset_from_user()`.
- ELF core-note style identifiers in the regset tables define how debuggers and coredump consumers interpret the register classes.
- Compat helpers are reused by `ptrace32.c` and TM compat regsets.

## Risks
- This file is ABI-defining: register ordering, sizes, active callbacks, and writable fields must remain stable.
- Several regsets depend on exact field adjacency within `thread_struct`; if layouts change without updating the `BUILD_BUG_ON` checks, user-visible data becomes corrupted.
- The distinction between “inactive” regsets, unavailable features, and writable subsets is subtle and spread across many small handlers.

## Test/Build Signals
- Many compile-time checks verify field adjacency and permissible layout assumptions.
- `CFLAGS_ptrace-view.o` injects `UTS_MACHINE`, which becomes the exported regset view name.
- Successful builds across compat/native, pkeys, BOOK3S_64, and TM feature combinations are key integration signals.
