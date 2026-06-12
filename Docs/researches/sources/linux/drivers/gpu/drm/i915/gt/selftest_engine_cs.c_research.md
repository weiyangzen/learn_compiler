# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine_cs.c

## Purpose
Selftests and performance probes for command streamer behavior. The live tests measure MI batch start and MI no-op costs, while the mock test validates engine MMIO base metadata ordering.

## Important APIs/Data Structures
- `intel_engine_cs_perf_selftests()`: live performance selftest entry.
- `intel_engine_cs_mock_selftests()`: mock metadata validation entry.
- `perf_begin()` / `perf_end()`: hold GT wakeref and force RPS waitboost state during measurements.
- `write_timestamp()`: emits `MI_STORE_REGISTER_MEM` for engine timestamp registers.
- `create_empty_batch()` and `create_nop_batch()`: create pinned internal batch VMAs.
- `trifilter()`: median-weighted filter for repeated timing samples.
- `intel_mmio_bases_check()`: validates `intel_engines[]` MMIO base tables.

## Control Flow
Performance tests skip platforms without usable CS timestamps. They boost the GT, iterate engines, create pinned batch buffers, submit kernel-context requests that store timestamps around command sequences, wait for completion, compute cycle deltas, and print filtered timing results.

`perf_mi_bb_start()` measures the overhead around an empty batch-buffer start. `perf_mi_noop()` subtracts the empty-batch cost from a larger MI_NOOP batch measurement. The mock test walks static engine metadata and verifies MMIO base entries are in descending graphics-version order and have nonzero bases before the sentinel.

## Dependencies
- Command-streamer opcodes from `intel_gpu_commands.h`.
- GT PM and RPS controls from `intel_gt_pm.h` and `intel_rps.h`.
- GEM object/VMA mapping and pinning APIs.
- Request, timeline, ring, timestamp, and selftest infrastructure.

## Integration Points
- Live perf entry uses `intel_gt_live_subtests()` and runs against real GT engines.
- Mock entry uses `i915_subtests()` and validates static engine metadata without live hardware execution.
- Results are diagnostic performance signals rather than functional API outputs.

## Risks
- Timing measurements are sensitive to PM state, RPS behavior, interrupts, and engine support differences.
- Timestamp register selection differs for older graphics versions and non-render engines.
- Batch VMA pinning and sync errors must unwind object references correctly.
- The mock MMIO metadata check can block builds/tests when adding new engine definitions with malformed version tables.

## Test/Build Signals
- Runtime logs report `MI_BB_START cycles` and `16K MI_NOOP cycles`.
- Failures include request timeouts, object/VMA allocation errors, and invalid MMIO base table diagnostics.
- Build signals include changed engine metadata structures or timestamp register macros.
