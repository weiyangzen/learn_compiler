# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_11_0_0.h

## Purpose

This header defines interrupt source IDs for GFX 11.0.0 graphics hardware. It expands the graphics interrupt map to include UTCL2, memory-access monitor, SDMA, RLC/FED, CP, GRBM, and SQ sources.

## Important APIs/Data Structures

- Macros follow `GFX_11_0_0__SRCID__NAME`.
- Low-numbered entries include `UTCL2_FAULT`, `UTCL2_DATA_POISONING`, and `MEM_ACCES_MON`.
- SDMA-in-GFX-vector entries cover atomic completion, trap, SRBM write protection, context empty, preemption, invalid doorbell, queue hang, page timeout/null/fault, VM hole, ECC, frozen, SRAM ECC, semaphore timeouts, and user fence.
- CP, RLC, GRBM, and SQ entries mirror modern graphics interrupt causes such as generic CP interrupt, EOP, privilege faults, preemption ACK, GPF, ECC, VM doorbell, RLC streaming performance monitor, GUI idle, and SQ interrupt.

## Control Flow

There is no code flow in the header. Hardware interrupt dispatch compares the IV source ID with these constants and branches in ASIC-specific interrupt handlers.

## Dependencies

The header has no includes. It depends on GFX 11.0.0 hardware source numbering and on driver code selecting this header for matching ASICs.

## Integration Points

It integrates with GFX v11 ring/fence signaling, SDMA interrupt handling when SDMA sources are represented in the GFX IV namespace, RAS/ECC handling, VM fault handling, preemption, queue hang detection, and GRBM/SQ debug reporting.

## Risks

Several source IDs represent fatal or reset-worthy events, so misrouting can hide GPU faults. The typo-preserving names and exact numbers are ABI-like driver contracts and should not be normalized casually. GFX 11 moves or adds SDMA-related sources compared with older graphics-only headers, so version mixups are risky.

## Test/Build Signals

Build signal: GFX 11 interrupt handlers should resolve both CP and SDMA source names. Runtime signal: fence interrupts, SDMA traps, ECC/data-poisoning events, and page-fault paths should report source IDs matching this table on GFX 11.0.0 hardware.
