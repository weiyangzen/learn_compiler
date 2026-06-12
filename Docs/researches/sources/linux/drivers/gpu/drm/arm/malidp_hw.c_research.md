# Research: sources/linux/drivers/gpu/drm/arm/malidp_hw.c

## Purpose
Implements Mali-DP hardware abstraction for DP500, DP550, and DP650. It contains format/layer tables, variant register maps, mode programming hooks, rotation-memory calculations, scaling coefficients, memory-write control, format helper functions, and DE/SE IRQ handling.

## Important APIs/Data Structures
- `malidp_device[MALIDP_MAX_DEVICES]` exposes variant-specific `struct malidp_hw` operations and register maps.
- Format tables map DRM FourCCs to layer masks and internal hardware IDs.
- `malidp_format_modifiers[]` lists supported AFBC and linear modifiers.
- Variant hooks include `query_hw`, `enter_config_mode`, `leave_config_mode`, `set_config_valid`, `modeset`, `rotmem_required`, `se_set_scaling_coeffs`, `se_calc_mclk`, `enable_memwrite`, and `disable_memwrite`.
- IRQ entry points include `malidp_de_irq_init()`, `malidp_se_irq_init()`, hardware init/fini helpers, and top/threaded IRQ handlers.

## Control Flow
Probe selects a variant through OF data and calls its `query_hw()` to populate line-size and rotation-memory limits. Modeset hooks program timing, sync polarity, background/output depth, and config mode state for each register map. Plane and writeback code query format IDs and bpp helpers. Atomic commit code calls config-valid and scaler hooks. IRQ handlers read block status, clear enabled interrupts, update config-valid wait state, handle vblank and user events, record debug errors, and complete memory-write jobs when SE signals end-of-write.

## Dependencies
- Linux clock, delay, IO, and type helpers.
- DRM FourCC, vblank, and print APIs.
- Register constants from `malidp_regs.h`, driver state from `malidp_drv.h`, and writeback connector helpers from `malidp_mw.h`.

## Integration Points
- `malidp_drv.c` stores one `struct malidp_hw_device` and calls variant hooks during probe, PM, and atomic commit.
- `malidp_planes.c` consumes layer descriptors, format IDs, bpp, rotation-memory, AFBC-only/linear-only decisions, and MMU offsets.
- `malidp_mw.c` uses memory-write hooks and SE writeback state.
- Debugfs error counters in `struct malidp_drm` are updated from IRQ paths.

## Risks
- Variant register maps differ substantially; using the wrong compatible or insufficient MMIO resource is dangerous.
- IRQ/config-valid sequencing is concurrency-sensitive because commit waits on IRQ-updated state.
- Memory-write state transitions (`MW_ONESHOT`, `MW_START`, `MW_RESTART`, `MW_STOP`) affect writeback completion and restart behavior.
- Format/modifier tables encode hardware limitations; missing a special case can allow unsupported AFBC scanout or reject valid formats.

## Test/Build Signals
- Build signal is successful linkage of all variant hooks referenced by `malidp_device[]`.
- Probe should report a matching DP product and hardware configuration.
- Runtime signals include vblank delivery, config-valid wakeups, debug error stats, AFBC format acceptance/rejection, scaler coefficient programming, and writeback job completion.
