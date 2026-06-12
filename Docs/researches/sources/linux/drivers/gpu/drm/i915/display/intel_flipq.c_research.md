# Research: sources/linux/drivers/gpu/drm/i915/display/intel_flipq.c

## Purpose
Implements DMC firmware flip queues for scheduling DSB-backed plane/general updates at presentation timestamps. It initializes queue MMIO offsets, enables/disables queue events, writes queue entries, advances tails, and handles DMC halt workarounds.

## Important APIs/Data Structures
- Uses per-CRTC `struct intel_flipq` entries with `start_mmioaddr`, `flipq_id`, and `tail`.
- Public APIs: `intel_flipq_supported()`, `intel_flipq_init()`, `intel_flipq_reset()`, `intel_flipq_enable()`, `intel_flipq_disable()`, `intel_flipq_add()`, `intel_flipq_exec_time_us()`, DMC halt/unhalt helpers, and `intel_flipq_dump()`.
- Queue IDs distinguish three plane queues, a general queue, and a deprecated fast queue.

## Control Flow
Support requires module parameter enablement, loaded DMC firmware, and platform/VRR conditions. Init waits for firmware and computes queue RAM offsets. Enable computes a scanline compare point before vblank based on DSB execution time, CDCLK, and SAGV blocking time, then enables a pipe DMC event and FQ control. Adding an entry checks room, converts relative PTS to current DMC timestamp, preempts DMC, writes LNL or PTL queue format, advances the tail, unpreempts, and wakes DMC.

## Dependencies
Uses DMC, DSB, vblank/scanline timing, VRR, display workarounds, MMIO accessors, pipe DMC register macros, CDCLK/SAGV state, and DRM logging.

## Integration Points
Integrated with atomic commit paths that use DSB and DMC queue scheduling, CRTC enable/disable/reset, and debug dumping. DSB helpers provide buffer head/size and wait/register writes for workarounds.

## Risks
Queue element formats differ between DISPLAY_VER < 30 and >= 30. Overflow checks rely on firmware head pointers and local tail state. Execution-time estimation affects whether DMC work completes before presentation. Preempt timeouts or incorrect scanline compare setup can stall or miss flips.

## Test/Build Signals
Build requires new DMC/DSB register definitions. Runtime signals include `intel_flipq_supported()` gating, successful DMC firmware load, queue dump showing expected entries, no overflow/preempt timeout logs, and correct presentation timing on supported platforms.
