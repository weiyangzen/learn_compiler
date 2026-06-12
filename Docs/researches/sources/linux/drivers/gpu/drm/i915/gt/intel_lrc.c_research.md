# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_lrc.c

## Purpose
`intel_lrc.c` manages logical ring context images for execlists/GuC-era engines. It builds generation-specific register-state layouts, allocates context state and rings, initializes PPGTT and workaround batch pointers, updates ring descriptor state before submission, manages context pin/unpin/destroy, and tracks per-context runtime.

## Important APIs/Data Structures
- Public lifecycle functions: `lrc_alloc()`, `lrc_pre_pin()`, `lrc_pin()`, `lrc_unpin()`, `lrc_post_unpin()`, `lrc_fini()`, and `lrc_destroy()`.
- Register-state functions: `lrc_init_regs()`, `lrc_reset_regs()`, `lrc_init_state()`, `lrc_update_regs()`, `lrc_update_offsets()`, and `lrc_check_regs()`.
- Workaround context functions: `lrc_init_wa_ctx()` and `lrc_fini_wa_ctx()`.
- Runtime functions: `lrc_runtime_start()`/`stop()` in the header call `lrc_update_runtime()` here.
- Internal static offset tables describe RCS/XCS context register layouts for Gen8, Gen9, Gen11, Gen12, DG2, and MTL.

## Control Flow
Context setup starts with `lrc_alloc()`, which allocates a GGTT-backed context image, creates a ring, and creates or adopts a timeline. Pinning maps the context object, initializes the state once, and updates the LRC descriptor and ring registers. `set_offsets()` decodes compact byte tables into MI_LOAD_REGISTER_IMM command streams with engine-relative MMIO offsets. `__lrc_init_regs()` initializes context control, PPGTT PDP/PML4 registers, workaround batch pointers, and clears STOP_RING. `lrc_update_regs()` writes ring start/head/tail/control, render RPCS/OA state, and Gen12 per-context workaround batches. Unpin checks debug redzones and releases maps; destroy requires idle/unpinned state before freeing context resources. Runtime accounting reads the saved context timestamp and accumulates positive deltas.

## Dependencies
This file depends on GEM LMEM/SHMEM allocation, GGTT VMA helpers, `intel_context`, `intel_engine`, ring allocation, PPGTT/GTT macros, GPU command definitions, OA/perf register initialization, MOCS indices through `gt->mocs`, and platform workaround predicates.

## Integration Points
Execlists and GuC submission code use the LRC lifecycle to provide context images and descriptors. Reset paths call LRC reset/update helpers through engine/context reset routines. Ring code provides the command ring recorded in the LRC image. PPGTT state is embedded via `ASSIGN_CTX_PDP()`/`ASSIGN_CTX_PML4()` from `intel_lrc_reg.h`. Workaround infrastructure consumes the WA batch setup and offsets.

## Risks
The context image layout is hardware ABI; wrong offsets can corrupt saved/restored engine state. Workaround batches must be cacheline/page bounded and correctly terminated. Protected-content run-alone handling, Gen12 predicate-disable WAs, and MOCS-based BLT WABB commands are platform-sensitive. The descriptor is cached until unpin, so stale GGTT offsets or ring pointers are dangerous. Runtime deltas can underflow when timestamps reset or wrap unexpectedly.

## Test/Build Signals
Compilation validates register constants and command encodings. Runtime signals include context creation, pinning, reset recovery, submission on RCS/XCS engines, and debug `lrc_check_regs()` warnings. Conditional coverage comes from `selftest_lrc.c`.
