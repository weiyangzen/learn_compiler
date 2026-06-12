# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_lrc.c

## Purpose
This file implements live selftests for i915 logical ring contexts. It validates software context images against hardware defaults, live register restore/save behavior, GPR clearing, timestamp monotonicity, context isolation, workaround batch execution, corrupted-context recovery, and per-process HW status page runtime accounting.

## Important APIs/data structures
- `intel_lrc_live_selftests()` is the exported entry point and runs only when `HAS_LOGICAL_RING_CONTEXTS()` is true.
- Helpers such as `live_lrc_layout()`, `live_lrc_fixed()`, `live_lrc_state()`, `live_lrc_gpr()`, `live_lrc_isolation()`, `live_lrc_timestamp()`, `live_lrc_garbage()`, `live_pphwsp_runtime()`, `live_lrc_indirect_ctx_bb()`, and `live_lrc_per_ctx_bb()` define the subtest families.
- Core data includes `struct intel_context`, `struct intel_engine_cs`, LRC register-state arrays, `engine->default_state`, context WA batch pages, and scratch VMAs.
- MI commands used include `MI_LOAD_REGISTER_IMM`, `MI_STORE_REGISTER_MEM`, semaphore waits, batch-buffer starts, and arbitration toggles.

## Control flow
The entry point dispatches a subtest table through `intel_gt_live_subtests()`. Layout tests pin and parse `engine->default_state`, compare it with `__lrc_init_regs()`, and verify assumed register offsets. State tests create contexts and requests that store live ring registers into a scratch VMA for comparison with expected ring state.

GPR and timestamp tests dirty or poison context state, use semaphores/preemption to force context switches, then read back registers to prove new contexts are sanitized and timestamps advance. Isolation tests record a reference context image, poison registers from another context, and compare snapshots to detect cross-context tampering. WA batch tests plant canaries in indirect or per-context batches and verify the batch observes each context's ring start. Garbage and PPHWSP tests stress recovery from corrupted LRC images and runtime counter monotonicity.

## Dependencies
- i915 LRC, ring, request, engine PM, reset, heartbeat, GEM internal objects, shmem helpers, and context state allocation.
- Selftest helpers for randomization, live tests, spinners, software fences, flush tests, and mock contexts.
- Generation-specific register layout and command encoding from i915 GT headers.

## Integration points
- Protects the execlists/LRC submission path by comparing software-generated context state against hardware images.
- Touches context-switch workaround batches used by engine setup and per-context WA handling.
- Exercises security-sensitive state isolation, since leaked GPR or register values could expose data across clients.

## Risks
- Many tests parse MI command streams and context images; hardware-generation layout changes can create false failures or missed coverage.
- Some paths are skipped unless broken selftests are enabled because known hardware issues pollute CI.
- Tests disable heartbeats, pin contexts, and manipulate LRC memory directly; cleanup and flush ordering are critical.
- Preemption and semaphore timing can be fragile on slow or heavily loaded systems.

## Test/build signals
- Build signal: requires LRC internals, `shmem_utils`, and selftest-only helpers.
- Runtime success means all LRC subtests return zero, `igt_flush_test()` passes after each engine phase, and logs show no context-image mismatches, GPR leakage, timestamp regression, WA canary failure, or runtime underflow.
