# Research: sources/linux/drivers/gpu/nova-core/falcon/gsp.rs

## Purpose
This file defines the GSP Falcon engine identity and GSP-specific Falcon helper methods.

## Important APIs and Data Structures
`struct Gsp(())` is an uninstantiable marker type implementing `RegisterBase<PFalconBase>`, `RegisterBase<PFalcon2Base>`, and `FalconEngine`. Its PFALCON base is `0x00110000` and PFALCON2 base is `0x00111000`. `Falcon<Gsp>` gains `clear_swgen0_intr()` and `check_reload_completed()`.

## Control Flow
`clear_swgen0_intr()` writes the SWGEN0 clear bit to the GSP Falcon IRQ clear register. `check_reload_completed()` polls secure scratch register 14 until boot stage 3 handoff is reported or the caller-provided timeout expires.

## Dependencies
The file depends on Falcon base traits, generated register wrappers, BAR0 MMIO access, polling, and `Delta` timeouts.

## Integration Points
`Gpu::new()` clears SWGEN0 after creating the GSP Falcon so GSP-generated queue interrupts can be recognized. GSP boot and sequencer code use the `Gsp` engine marker for typed register access and Falcon operations.

## Risks
Incorrect register base constants would redirect all GSP Falcon accesses. `check_reload_completed()` reports `Result<bool>` but maps success to `true`; callers need to interpret timeout errors separately. Clearing SWGEN0 too late could leave stale interrupt state.

## Test/Build Signals
Signals include successful typed compilation of GSP Falcon register accesses, no invalid base assertions, queue interrupt behavior after clearing SWGEN0, and scratch polling success when reload/resume paths are used.
