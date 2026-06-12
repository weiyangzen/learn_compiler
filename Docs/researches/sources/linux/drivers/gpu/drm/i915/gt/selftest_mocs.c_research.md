# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_mocs.c

## Purpose
This file verifies that Memory Object Control State and L3 cache-control tables are programmed correctly for kernel contexts, fresh user contexts, and after engine/global resets.

## Important APIs/data structures
- `intel_mocs_live_selftests()` is the live-test entry point.
- `struct live_mocs` groups the expected `drm_i915_mocs_table`, optional MOCS/L3CC table pointers, a scratch VMA, and CPU mapping.
- `live_mocs_init()` loads platform MOCS settings and allocates scratch storage.
- `read_regs()`, `read_mocs_table()`, and `read_l3cc_table()` emit `MI_STORE_REGISTER_MEM` commands to capture registers.
- `check_mocs_table()` and `check_l3cc_table()` compare captured values with expected table entries.

## Control flow
The entry point skips devices without MOCS settings and runs kernel, clean-context, and reset subtests. Initialization selects the expected global/engine MOCS and render L3CC tables and creates a pinned scratch VMA. For each engine/context, `check_mocs_engine()` clears scratch memory, emits register-store commands through a request, waits for completion, and compares captured dwords.

The reset test locks global reset handling, modifies scheduler policy for fast reset, creates a context, checks MOCS after idle reset, active spinner reset, and GT reset when supported, then restores policy and releases resources.

## Dependencies
- i915 MOCS table helpers, engine PM, GPU command emission, GGTT scratch allocation, request waiting, and reset infrastructure.
- Selftest helpers for GEM scratch VMAs, mock contexts, spinners, reset lock, and scheduler policy modification.

## Integration points
- Confirms hardware state emitted by normal engine/context initialization and reset restoration paths.
- Handles global MOCS register layouts versus per-engine MOCS offsets, and render-only L3CC table checks.
- Accounts for MCR register ranges where command-stream register reads cannot verify CPU-routed MCR behavior.

## Risks
- MCR-ranged L3CC registers are skipped for command-stream verification, so coverage there is intentionally limited.
- Reset behavior differs under GuC submission, requiring the test to avoid KMD-triggered per-engine resets in some cases.
- Scratch offset accounting must remain within one page as table sizes change.

## Test/build signals
- Build signal: requires MOCS helper macros, i915 command definitions, and live selftest infrastructure.
- Runtime success means captured MOCS/L3CC values match expected tables before and after resets and no request wait times out.
