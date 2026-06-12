# Research: sources/linux/drivers/gpu/drm/xe/xe_memirq.h

## Purpose
`xe_memirq.h` declares the memory-based interrupt API for initialization, pointer programming, interrupt dispatch, GuC configuration, and pending software interrupt checks.

## Important APIs/Data Structures
The header forward-declares `struct xe_guc`, `struct xe_hw_engine`, and `struct xe_memirq`. It declares initialization, source/status/mask GGTT pointer accessors, reset/postinstall hooks, HWE and tile-wide handlers, GuC setup, and `xe_memirq_guc_sw_int_0_irq_pending()`.

## Control Flow
Callers initialize `struct xe_memirq`, program returned pointers into LRCs and GuC self config, enable or disable handling during IRQ install/reset, and call handlers from top-level interrupt paths.

## Dependencies
The header includes `<linux/types.h>`. Concrete layout constants and state live in `xe_memirq_types.h`.

## Integration Points
The API connects `xe_irq.c`, `xe_lrc.c`, GuC setup, and SR-IOV VF recovery checks to the memory IRQ implementation.

## Risks
The API assumes it is called only on platforms where memory interrupts are used and initialization succeeded. Pointer helpers require a valid BO and valid hardware engine instance.

## Test/Build Signals
Build success requires the implementation to provide all symbols. Runtime validation includes correct interrupt dispatch through memory bytes rather than MMIO identity registers.
