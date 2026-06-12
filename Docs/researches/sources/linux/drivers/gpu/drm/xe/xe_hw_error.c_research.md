# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_error.c

## Purpose
`xe_hw_error.c` handles platform hardware error interrupts and boot-time hardware error processing for discrete Xe devices. It maps hardware error classes to RAS severities, logs GT/SOC/CSC errors, updates RAS counters, clears status registers, and enables runtime survivability mode for CSC firmware errors.

## Important APIs/Data Structures
- Public APIs are `xe_hw_error_irq_handler` and `xe_hw_error_init`.
- Static string tables decode PVC master/slave global and local SOC error bits and HEC firmware error bits.
- `xe_hw_error_map` maps device error source bits to DRM RAS components.
- `hw_err_to_severity` maps correctable errors to correctable severity and fatal/nonfatal errors to uncorrectable severity.
- `tile->csc_hw_error_work` schedules survivability-mode enablement outside IRQ context.

## Control Flow
- Init exits for non-discrete devices and SR-IOV VFs, initializes CSC error work on the root tile, initializes RAS info for PVC, and processes any boot-time errors by reading `GFX_MSTR_IRQ` on each tile.
- IRQ handler optionally injects CSC errors when fault injection is enabled, then checks each hardware error class bit in `master_ctl`.
- Source handler locks `xe->irq.lock`, reads the device error status register for the class, handles blank status, routes CSC errors specially, logs mapped GT/SOC errors, and clears the device error status.
- CSC handler is Battlemage-specific; it reads HEC uncorrected status and firmware error details, logs them, schedules survivability mode, and clears HEC status.
- GT handler is PVC-specific; it reads GT vector registers, counts set bits into RAS counters, logs source categories, reads/clears aggregate GT status once, and clears vector registers.
- SOC handler is PVC-specific; it masks IEH reporting, clears correctable errors directly or decodes fatal/nonfatal master/slave local/global registers, then unmasks IEH reporting.

## Dependencies
- Depends on hardware error, GSC, and IRQ register definitions; DRM RAS helpers; Xe device/tile/MMIO helpers; survivability mode; fault injection; bitmap iteration; and IRQ locking.
- Uses `xe_drm_ras_init` and RAS counter arrays stored in `xe->ras`.

## Integration Points
- Top-level interrupt handling calls `xe_hw_error_irq_handler` with the master interrupt register value.
- Driver initialization calls `xe_hw_error_init` to set up RAS state and process errors latched before driver load.
- CSC firmware errors integrate with runtime survivability mode to handle unrecoverable graphics device state.
- RAS users observe counters updated by GT and SOC handlers on supported platforms.

## Risks
- Platform gating is strict: PVC-specific GT/SOC logic and Battlemage-specific CSC logic return silently elsewhere.
- Error status registers are clear-on-write in many paths; incorrect ordering could lose diagnostics.
- IRQ lock is held while reading and clearing status; long or sleeping operations must remain outside this region, hence the CSC work item.
- RAS counter arrays may be absent; source handler checks `info` before updating mapped components.
- Fault injection is debugfs-dependent and can trigger survivability mode intentionally.

## Test/Build Signals
- Build coverage should include fault injection enabled/disabled, PVC RAS support, Battlemage CSC support, discrete and SR-IOV branches.
- Runtime signals include boot-time error processing logs, interrupt-time error logs, RAS counter increments for PVC GT/SOC errors, CSC survivability work scheduling, and cleared status registers after handling.
