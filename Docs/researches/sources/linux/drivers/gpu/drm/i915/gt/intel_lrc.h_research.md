# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_lrc.h

## Purpose
`intel_lrc.h` exposes the public logical ring context API and key context-image constants used by submission and reset code.

## Important APIs/Data Structures
- Context image layout constants: `LRC_PPHWSP_PN`, `LRC_STATE_PN`, `LRC_STATE_OFFSET`, and scratch offsets.
- Lifecycle functions allocate, pin, reset, unpin, finish, and destroy LRC-backed `intel_context` objects.
- State functions initialize/update/check LRC register state.
- Runtime helpers `lrc_runtime_start()` and `lrc_runtime_stop()` update `intel_context_stats`.
- Descriptor bit definitions describe context addressing mode, validity, priority, ID fields, and GuC/Xe_HP context ID layout.
- `DG2_PREDICATE_RESULT_WA`, `DG2_PREDICATE_RESULT_BB`, and `lrc_indirect_bb()` expose Gen12 workaround batch offsets.

## Control Flow
Callers allocate LRC state for an `intel_context`, pin it with an engine and WW context, submit work using the descriptor/register state, update runtime on context activity transitions, and unpin/fini/destroy when inactive. The inline runtime helpers skip barrier contexts and avoid double-start/double-stop updates.

## Dependencies
The header depends on `intel_context.h`, Linux bitfield/types helpers, and priority list type declarations. It forward-declares GEM, engine, ring, and kref structures to avoid heavy includes.

## Integration Points
Execlists and GuC context ops use these declarations. Reset code uses `lrc_reset()`/`lrc_reset_regs()` indirectly through engine reset paths. Context runtime queries depend on `lrc_update_runtime()`. `intel_lrc_reg.h` supplies register-index constants consumed by the implementation.

## Risks
Descriptor bit fields are hardware-visible and generation-specific. Misusing runtime helpers while a context is not pinned or has invalid register state can read stale timestamps. The header's layout constants must match the allocation and initialization code in `intel_lrc.c`.

## Test/Build Signals
Build coverage comes from submission backends, reset, and context code. Runtime signals include successful context pin/submit/unpin cycles and stable runtime accounting under selftests and hang/reset tests.
