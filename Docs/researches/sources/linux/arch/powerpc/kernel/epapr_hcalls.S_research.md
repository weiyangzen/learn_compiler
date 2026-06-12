# Research: sources/linux/arch/powerpc/kernel/epapr_hcalls.S

## Purpose
Defines patchable assembly stubs for ePAPR hypercalls and, on relevant 32-bit/Book3E configurations, an `EV_IDLE` hypercall-based idle loop.

## Important APIs/data structures
- `_GLOBAL(epapr_ev_idle)`: idle routine for non-64-bit builds.
- Patch targets `epapr_ev_idle_start` and `epapr_hypercall_start`.
- Exported `epapr_hypercall_start`.

## Control flow
- `epapr_ev_idle` marks the current thread as napping, enables interrupts, loads the `EV_IDLE` token, and falls into a patchable instruction window.
- The default window returns `-1` and loops, so real hypercall behavior only exists after instruction patching.
- `epapr_hypercall_start` is a generic patchable hypercall entry stub with the same default `-1` return behavior.

## Dependencies
- Depends on ePAPR token macros, thread-info offsets, PowerPC assembly helpers, and the patching logic implemented in `epapr_paravirt.c`.

## Integration points
- `epapr_paravirt.c` patches these stubs using the `hcall-instructions` DT property.
- `epapr_ev_idle` can be installed into `ppc_md.power_save`.

## Risks
- Until patched, the stubs do not perform real hypercalls; callers must not assume functionality before early init completes.
- The idle loop relies on `_TLF_NAPPING` so that only interrupts return to the caller; mismatches with exception return code would strand the CPU in the loop.

## Test/build signals
- Build signal is successful export of `epapr_hypercall_start` and conditional inclusion of `epapr_ev_idle`.
- Runtime signals include successful DT patching and functional hypercall/idle behavior under ePAPR-aware hypervisors.
