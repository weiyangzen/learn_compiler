# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsb.c

## Purpose
`intel_dsb.c` implements Display State Buffer support. A DSB is a display-side DMA command queue used to batch pipe/plane/transcoder register writes and timing waits, reducing CPU MMIO work during atomic commits.

## Important APIs/data structures
The internal `struct intel_dsb` tracks engine id, command buffer, CRTC, buffer size/free position, last instruction metadata for indexed writes, chicken bits, and dewake scanline. Public APIs create, fill, finish, chain, commit, wait, and clean up DSBs: `intel_dsb_prepare()`, `intel_dsb_reg_write*()`, wait/poll helpers, `intel_dsb_gosub()`, `intel_dsb_chain()`, `intel_dsb_commit()`, `intel_dsb_wait()`, and `intel_dsb_irq_handler()`.

## Control flow
`intel_dsb_prepare()` checks feature/module enablement, holds display runtime PM, allocates a parent-provided DSB buffer, computes DSB chicken bits, and returns a context. Emit helpers append 8-byte-aligned instructions, coalesce indexed writes, and align command tails to cachelines. Finish flushes the mapped buffer. Commit writes DSB control, interrupt mask, PM control, head, and tail registers. Wait polls idle, halts and dumps on timeout, then resets context state and interrupt status. IRQ handling clears interrupt bits, sends pending vblank events on programmed-completion interrupts, and logs hardware errors.

## Dependencies
The file depends on iopoll, DRM vblank/events, parent DSB buffer callbacks, display register access, runtime PM, CRTC state helpers, PSR, VRR, vblank timing, and watermark latency.

## Integration points
Atomic commit code uses DSBs for plane and pipe programming. PSR/VRR logic influences wait windows and chicken bits. Parent display interfaces allocate GGTT-backed buffers. IRQ code integrates with DRM event delivery.

## Risks
This file is alignment-sensitive: instructions are 8-byte aligned and tails cacheline aligned. GOSUB has extra placement requirements. Timeout/error handling must avoid stale state. Scanline waits depend on VRR, PSR, and delayed-vblank timing; wrong windows can miss vblank evasion or hang.

## Test/build signals
Runtime signals include successful atomic commits with `enable_dsb`, no DSB busy timeout logs, correct vblank event delivery, and no GTT/ATS/poll/response/GOSUB error interrupts. Build coverage verifies register and parent-interface signatures.
