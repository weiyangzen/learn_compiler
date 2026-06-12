# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq_private.h

## Purpose
Implements private ISP2401 input-system IRQ register access and debug state helpers.

## Important APIs/Data Structures
Provides `isys_irqc_state_get()`, `isys_irqc_state_dump()`, `isys_irqc_reg_store()`, and `isys_irqc_reg_load()` using `isys_irqc_state_t` and register indices.

## Control Flow
State get reads edge, mask, status, enable, and level registers but skips the write-only clear register. Register helpers compute base plus index stride and perform device access.

## Dependencies
Depends on `isys_irq_global.h` and `isys_irq_local.h`; relies on `ISYS_IRQ_BASE`, `ia_css_device_*`, `assert`, and `ia_css_debug_dtrace()` from including context.

## Integration Points
Included by IRQ public implementation and diagnostic paths for low-level register access.

## Risks
Header-defined functions can create duplicate definitions if included without inline controls. Assertions guard ids and register index bounds, but not in all build modes.

## Test/Build Signals
Compilation validates register constants and base symbols. Runtime signals include correct IRQ enablement and readable diagnostic dumps.
