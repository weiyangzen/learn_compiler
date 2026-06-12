# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_workarounds.c

## Purpose
This file implements live i915 selftests for GT and engine workaround programming, with emphasis on whitelisted/nonprivileged register handling and workaround preservation across resets. It verifies that expected workaround lists are programmed, that user-visible whitelist slots are preserved, that writable whitelist registers behave as intended, and that context isolation prevents one context's register writes from leaking into another.

## Important APIs/Data Structures
The main test entry point is `intel_workarounds_live_selftests()`, which registers `live_dirty_whitelist`, `live_reset_whitelist`, `live_isolated_whitelist`, `live_gpu_reset_workarounds`, and `live_engine_reset_workarounds`. `struct wa_lists` stores reference GT, engine, and context workaround lists. Helper APIs build requests (`request_add_sync`, `request_add_spin`), read `RING_FORCE_TO_NONPRIV` slots (`read_nonprivs`), create scratch batches (`create_batch`), and compare captured register state (`check_whitelisted_registers`).

## Control Flow
The selftests build reference workaround state, submit GPU batches that read or write whitelisted registers, wait for completion, and compare CPU-visible result buffers. Reset tests acquire the global reset lock, trigger engine, GuC, or full GT reset paths, then re-run whitelist and workaround validation. Isolation tests create two contexts, scrub writable whitelist registers in one, read both, and compare default versus modified values.

## Dependencies
It depends on i915 GEM object/VMA allocation, intel contexts and requests, MI command emission, reset helpers, `igt_spinner`, scheduler policy helpers, and workaround list verification from the i915 workaround subsystem.

## Integration Points
The file integrates with the i915 live selftest framework through `SUBTEST()` and `intel_gt_live_subtests()`. It exercises engine reset, full GPU reset, GuC submission reset behavior, context save/restore, and engine whitelist configuration generated elsewhere.

## Risks
The tests can wedge the GT if a register write hangs or a reset does not complete. Several registers are explicitly pardoned or treated as write-only, so platform tables must stay aligned with hardware behavior. Timeout constants and spinner assumptions can be sensitive on slow or heavily loaded systems.

## Test/Build Signals
The build signal is successful compilation under i915 selftest configuration. Runtime signal is the return value from `intel_workarounds_live_selftests()` plus logged mismatch details for invalid whitelist slots, non-restored workaround lists, unwritable registers, reset failures, or context leakage.
