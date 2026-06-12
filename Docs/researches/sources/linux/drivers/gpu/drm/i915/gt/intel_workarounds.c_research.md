# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_workarounds.c

## Purpose
Central i915 GT workaround implementation. It builds, applies, emits, and verifies hardware workaround lists for context images, GT/global registers, per-engine registers, and non-privileged register whitelists across many Intel graphics generations and GT IP ranges.

## Important APIs/Data Structures
- `struct i915_wa` and `struct i915_wa_list`: sorted register workaround entries with clear/set/read masks, masked-register handling, and MCR register tagging.
- `intel_engine_init_ctx_wa()` / `intel_engine_emit_ctx_wa()`: initialize context workarounds and emit them through MI load-register commands into a request.
- `intel_gt_init_workarounds()`, `intel_gt_apply_workarounds()`, `intel_gt_verify_workarounds()`: manage global GT workaround programming and verification.
- `intel_engine_init_whitelist()` / `intel_engine_apply_whitelist()`: build and program userspace register whitelist slots.
- `intel_engine_init_workarounds()`, `intel_engine_apply_workarounds()`, `intel_engine_verify_workarounds()`: manage engine-reset-domain workaround lists.
- Generation-specific helpers such as `gen6_ctx_workarounds_init()`, `gen12_ctx_workarounds_init()`, `dg2_ctx_workarounds_init()`, `xelpg_ctx_workarounds_init()`, platform GT init helpers, whitelist builders, and engine WA builders.

## Control Flow
Initialization starts with `wa_init_start()`, adds register entries through `wa_add()` or MCR-aware variants, then trims and logs through `wa_init_finish()`. `_wa_add()` keeps entries sorted by MMIO offset, merges duplicate register programming, and tracks both physical entry count and logical workaround count.

Context workaround flow dispatches from `__intel_engine_init_ctx_wa()` by engine class and platform generation. Render engines receive most generation-specific context WAs; gen12+ also receives fake context programming for GT-level context registers. `intel_engine_emit_ctx_wa()` flushes the request, reserves ring space, performs required read-modify-write under forcewake and MCR locking, then emits MI register-load commands.

GT and engine workarounds follow the same list model but are applied directly via MMIO in `wa_list_apply()`. Verification either reads MMIO directly for GT lists or uses `MI_STORE_REGISTER_MEM` through a kernel context in `engine_wa_list_verify()` so engine workarounds are sampled from the command streamer path.

Whitelist flow builds a list of allowed privileged registers for the platform, writes `RING_FORCE_TO_NONPRIV` slots, and clears unused slots to avoid stale permissions.

## Dependencies
- Register definitions and platform predicates from `i915_reg.h`, `intel_engine_regs.h`, `intel_gt_regs.h`, and GMD/display register headers.
- GT, engine, uncore, ring, and context infrastructure: `intel_gt`, `intel_uncore`, `intel_context`, `intel_ring`, forcewake, and MCR helpers.
- Command-streamer opcodes from `intel_gpu_commands.h`.
- GGTT/VMA and request machinery for command-streamed verification.
- Optional selftest inclusion through `selftest_workarounds.c` under `CONFIG_DRM_I915_SELFTEST`.

## Integration Points
- Device and GT initialization call the init functions to populate persistent lists.
- GPU reset, engine reset, suspend/resume, and resume-like restore paths call the apply functions.
- Request/context setup calls `intel_engine_emit_ctx_wa()` to seed golden context state.
- GuC ADS handling depends on engine WA lists for save/restore around GuC-controlled resets.
- Userspace command validation relies on whitelist programming to expose selected privileged registers safely.

## Risks
- Platform condition mistakes can silently omit required WAs or apply stale WAs to newer hardware.
- Duplicate register merging is mask-sensitive; wrong clear/set/read masks can erase another workaround or make verification ineffective.
- MCR registers need correct steering and multicast handling; command-streamer verification skips known CPU-steered MCR ranges.
- Forcewake and uncore locking order is critical around read-modify-write sequences.
- Whitelist entries expand userspace register access, so flag and slot errors have security and stability impact.

## Test/Build Signals
- Build failures usually surface as missing register macros, platform helpers, or command opcode definitions.
- Runtime signals include `gt_err()` workaround lost messages, debug GEM verification failures, GPU reset regressions, and hangcheck reports.
- i915 selftests under the workarounds include path and live engine/GT reset paths provide the most direct validation.
