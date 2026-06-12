# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsb.h

## Purpose
`intel_dsb.h` declares the public Display State Buffer API used by atomic display programming code.

## Important APIs/data structures
The header defines `enum intel_dsb_id` with three DSB engines and `I915_MAX_DSBS`, forward-declares display and atomic types, and exposes DSB buffer inspection, allocation, instruction emission, timing waits, chaining, commit, wait, cleanup, execution-time estimation, and IRQ handling APIs.

## Control flow
Callers allocate a DSB with `intel_dsb_prepare()`, emit register writes/waits/polls/noops or chained sub-DSBs, call `intel_dsb_finish()` or `intel_dsb_gosub_finish()`, trigger execution through `intel_dsb_commit()`, and then synchronize with `intel_dsb_wait()` or IRQ completion as appropriate.

## Dependencies
The header includes Linux types and `i915_reg_defs.h` for `i915_reg_t`. It avoids including the full DSB register map; register definitions live in `intel_dsb_regs.h`.

## Integration points
The API is consumed by plane, watermark, vblank evasion, and atomic commit code that wants to batch display MMIO. `intel_dsb_irq_handler()` is wired from display interrupt handling.

## Risks
The API accepts opaque `struct intel_dsb *`; misuse after cleanup or before finish/commit is not prevented at type level. Callers must provide accurate `max_cmds` to avoid buffer overflow warnings and use scanline wait helpers with valid atomic state.

## Test/build signals
Compile checks catch function signature drift. Runtime validation includes DSB-enabled modesets, no buffer overflow warnings, stable IRQ completion, and fallback to MMIO when `intel_dsb_prepare()` returns NULL.
