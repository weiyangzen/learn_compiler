# Research: sources/linux/drivers/mfd/arizona-irq.c

## Purpose
Implements interrupt routing for Arizona codec MFD devices. It creates a small parent IRQ domain, attaches variant-specific regmap IRQ chips for always-on and main interrupt blocks, and exports child-facing IRQ helper APIs.

## Important APIs/Data Structures
- `arizona_request_irq()`, `arizona_free_irq()`, and `arizona_set_irq_wake()` translate logical Arizona IRQ IDs to Linux IRQs.
- `arizona_irq_thread()` resumes the device, checks AOD and main status registers, and dispatches nested IRQs.
- `arizona_irq_init()` selects regmap IRQ chips based on type and revision, configures polarity, creates mappings, and requests primary/core IRQs.
- `arizona_irq_exit()` frees core IRQs, regmap IRQ chips, mappings, domain, and primary IRQ.

## Control Flow
Initialization disables wake sources, derives trigger flags from platform data or IRQ controller metadata, optionally flips IRQ polarity, creates a two-entry domain, attaches AOD and main regmap IRQ chips, handles legacy IRQ GPIO cases, requests the primary threaded IRQ, and registers boot-done/control-interface handlers. The primary IRQ thread fans out to nested regmap IRQ domains while runtime PM keeps the codec accessible.

## Dependencies
Depends on regmap IRQ, IRQ domains, PM runtime, legacy GPIO support when enabled, Arizona register definitions, and variant IRQ chip symbols.

## Integration Points
Arizona child drivers request logical codec IRQs through exported helpers instead of touching regmap IRQ internals. `arizona-core.c` calls init/exit and registers clock/error handlers through the same API.

## Risks
IRQ polarity errors can permanently lose level-triggered events. Revision-specific WM5110 IRQ chip selection must remain correct. The cleanup path assumes AOD mappings/chips exist when expected; mismatched partial init changes can leak or double-free IRQ resources.

## Test/Build Signals
Runtime tests should cover primary IRQ firing, AOD and main nested IRQ dispatch, child request/free paths, wake enable/disable, suspend/resume IRQ toggling, and systems with corrected low-level ACPI/DT IRQ triggers.
