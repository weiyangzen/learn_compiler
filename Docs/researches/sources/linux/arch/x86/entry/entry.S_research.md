# Research: sources/linux/arch/x86/entry/entry.S

## Purpose
This common x86 entry assembly file hosts low-level helper routines and exported symbols shared by 32-bit and 64-bit entry paths, especially for branch prediction barriers, warning traps, and mitigation-related symbols.

## Important APIs and Data Structures
- Exported functions:
  - `write_ibpb`
  - `__WARN_trap`
- Exported code symbol: `x86_verw_sel`
- Thunk generation: `THUNK warn_thunk_thunk, __warn_thunk`
- Optional exported alias: `__ref_stack_chk_guard` under stack protector and SMP configs.

## Control Flow
- `write_ibpb` writes `MSR_IA32_PRED_CMD` using `wrmsr` and may fill the return stack buffer using `FILL_RETURN_BUFFER` when required by CPU bugs.
- `__WARN_trap` triggers a `ud1` trap sequence used by warning paths.
- `x86_verw_sel` places a kernel data-segment selector in an entry-text location so late return-to-user mitigation code can reference it with KPTI enabled.
- The file mostly defines helpers; it is not a full syscall or interrupt dispatcher.

## Dependencies
- `calling.h` for thunk support.
- x86 MSR and mitigation headers, unwind hints, and cache alignment definitions.
- KVM uses some exported symbols directly.

## Integration Points
- Shared by both 32-bit and 64-bit x86 entry subsystems.
- Exports `write_ibpb` and `x86_verw_sel` for KVM-related use.
- Supplies a common warning thunk target used by entry-side code generation.

## Risks
- These routines are mitigation-adjacent and execute in sensitive contexts; ordering and placement matter.
- Exported low-level symbols become ABI-like dependencies for other architecture code.

## Test/Build Signals
- Build validation includes successful assembly, export generation, and objtool acceptance of noinstr/entry sections.
- Runtime signals come from working warning paths, mitigation flows, and KVM users of the exported symbols.
