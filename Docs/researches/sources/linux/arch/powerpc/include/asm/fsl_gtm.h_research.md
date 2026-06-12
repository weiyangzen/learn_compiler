# Research: sources/linux/arch/powerpc/include/asm/fsl_gtm.h

## Purpose
Declares the PowerPC interface to Freescale General-purpose Timers Module 16-bit timers. It exposes timer acquisition and programming primitives without embedding policy.

## Important APIs/Data Structures
- `struct gtm_timer` stores the owning `gtm`, IRQ number, reservation state, and MMIO register pointers.
- `gtm_get_timer16()` and `gtm_get_specific_timer16()` allocate timer handles.
- `gtm_set_timer16()`, `gtm_set_exact_timer16()`, `gtm_stop_timer16()`, and `gtm_ack_timer16()` control the hardware.

## Control Flow
- Clients acquire a timer handle, configure a timeout or exact count, service IRQ events, then release the handle with `gtm_put_timer16()`.
- The header shows the lifecycle but leaves the register programming implementation out of line.

## Dependencies
- Uses Linux integer types and `__iomem` register annotations.
- Expects a separate `struct gtm` provider to own the actual module instance.

## Integration Points
- Timer users in SoC drivers depend on this abstraction instead of open-coding GTM register offsets.
- The `irq` field and event acknowledge API indicate integration with the Linux IRQ subsystem.

## Risks
- The interface exposes raw register-pointer-backed state, so stale handles or double ownership would be dangerous.
- Exact-timer semantics depend on hardware limits that are not restated in this header.

## Test/Build Signals
- Build coverage comes from timer-driver users and the out-of-line GTM implementation.
- Runtime validation is primarily timer expiration, reload behavior, and proper interrupt acknowledgment.
