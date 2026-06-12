# Research: sources/linux/arch/parisc/kernel/perf_regs.c

## Purpose
Bridges perf register sampling to the PARISC pt_regs layout and selects the correct sampled-register ABI for native versus compat tasks.

## Important APIs/Data Structures
- Functions: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`.
- Key data structures: `struct pt_regs`.
- Notable macros/constants: `REG_RESERVED`.

## Control Flow
The implementation is organized around perf_reg_value, perf_reg_validate, perf_reg_abi. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/perf_event.h>`, `<linux/perf_regs.h>`, `<asm/ptrace.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Used by the generic perf event code when users request register snapshots on PARISC.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- The IAOQ selector path reads from `regs->iasq[...]` in this revision, which looks like a queue-selection bug and would misreport sampled instruction addresses.
- The switch must stay synchronized with `PERF_REG_PARISC_*` numbering or perf will silently sample the wrong slots.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `REG_RESERVED`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
