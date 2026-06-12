# Research: sources/linux/arch/m68k/include/asm/atariints.h

## Purpose
This header defines Atari interrupt numbering and exposes inline helpers for manipulating MFP-based interrupt controller registers.

## Important APIs/Data Structures
Important constants include `STMFP_SOURCE_BASE`, `TTMFP_SOURCE_BASE`, `SCC_SOURCE_BASE`, `VME_SOURCE_BASE`, `NUM_ATARI_SOURCES`, and the many `IRQ_MFP_*`, `IRQ_TT_MFP_*`, `IRQ_SCC*`, and shared timer IRQ IDs. The main inline helpers are `get_mfp_bit`, `set_mfp_bit`, `clear_mfp_bit`, `atari_enable_irq`, `atari_disable_irq`, `atari_turnon_irq`, `atari_turnoff_irq`, `atari_clear_pending_irq`, and `atari_irq_pending`. VME helpers `atari_register_vme_int` and `atari_unregister_vme_int` round out the API.

## Control Flow
The header encodes IRQ-control flow in small inline register operations. `get_mfp_bit` and friends compute the correct MFP register address from the IRQ source index, then use byte-sized memory or inline assembly operations to set, clear, or query enable, mask, pending, and service state.

## Dependencies
It depends on `asm/irq.h` and `asm/atarihw.h`, especially the `st_mfp` register definition exported there.

## Integration Points
The Atari IRQ subsystem, timer code, serial/SCC drivers, and VME interrupt users all depend on this header to translate Linux IRQ actions into MFP register operations.

## Risks
The register-address arithmetic is compact but non-obvious, so changes are easy to get wrong. The distinction between masking, enabling, and clearing pending state is also hardware-significant; confusing the helper families can lose interrupts or leave them latched.

## Test/Build Signals
Signals are successful compilation of Atari IRQ code and correct runtime interrupt masking, pending-state handling, timer delivery, and VME registration behavior.
