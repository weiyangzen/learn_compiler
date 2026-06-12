# Research: sources/linux/arch/arm/mach-sa1100/include/mach/reset.h

## Purpose
This header wraps the SA1100 reset-status register in symbolic bit names and a tiny clearing helper. It gives platform code a readable way to inspect and acknowledge reset causes.

## Important APIs/Data Structures
Important items are `RESET_STATUS_HARDWARE`, `RESET_STATUS_WATCHDOG`, `RESET_STATUS_LOWPOWER`, `RESET_STATUS_GPIO`, `RESET_STATUS_ALL`, and the inline `clear_reset_status(mask)` helper. The helper writes the selected bits back to `RCSR`.

## Control Flow
There is no meaningful control flow beyond the inline write. Higher-level code decides when to sample reset causes and which causes to clear after handling them.

## Dependencies
It depends on `hardware.h` for `RCSR` register access. Consumers must also know SA1100 reset semantics, especially that writing a bit clears it.

## Integration Points
This interface is relevant to suspend/resume and restart code, since low-power wakeups map onto one of the reset-status bits. It is the readable face of the raw `RCSR` register.

## Risks
Reset-cause handling is inherently stateful; clearing bits too early can destroy forensic information for later stages. The helper is simple enough that callers can accidentally clear more than intended by passing broad masks.

## Test/Build Signals
Build success is trivial because the file is small and inline-only. Runtime validation would involve observing stable reset-cause reporting across hardware resets, watchdog resets, and low-power resume paths.
