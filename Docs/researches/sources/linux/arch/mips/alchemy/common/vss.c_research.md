# Research: sources/linux/arch/mips/alchemy/common/vss.c

## Purpose
This file implements a temporary software interface for Au1300 VSS media-block power gating. It sequences clock, reset, gate timers, and footer/isolation control for individual media power domains until those operations can be moved into the clock framework.

## Important APIs/Data Structures
- Public API: `au1300_vss_block_control(int block, int enable)`, exported GPL-only.
- Internal helpers `__enable_block()` and `__disable_block()` implement the documented gate/clock/footer sequence.
- `VSS_ADDR(block)` computes the per-block control register base.
- A global `au1300_vss_lock` enforces one-at-a-time block transitions.

## Control Flow
Clients call `au1300_vss_block_control()`, which first verifies the running CPU is Au1300 and then serializes the transition with `spin_lock_irqsave()`. The enable path asserts reset with clock enabled, programs maximum gate timing, progressively enables footer bits, starts the FSM, deasserts reset, and finally enables isolation cells. The disable path reverses that process by disabling isolation cells, stopping the FSM, asserting reset, disabling the clock, and removing the footers.

## Dependencies
- Alchemy CPU-type detection and VSS base address constants.
- Raw MMIO access and Linux spinlocks.

## Integration Points
This file is a low-level power-domain primitive intended to be used by media-related board or driver code on Au1300. Its role is transitional, and comments explicitly state that proper clock-framework integration should replace it.

## Risks
- The interface silently no-ops on non-Au1300 CPUs, which avoids crashes but can mask misrouted callers.
- Power-domain sequencing is hardware-timed and hard-coded; mistakes here can leave blocks half-powered or electrically isolated.
- The lock serializes all blocks globally, which is safe but can become a bottleneck if many domains are toggled frequently.

## Test/Build Signals
- Build success is straightforward because the file is small and self-contained.
- Runtime validation requires exercising media blocks that depend on VSS gating and observing successful block startup and clean shutdown.
- Power-related hangs or inaccessible media peripherals are the main failure signals.
