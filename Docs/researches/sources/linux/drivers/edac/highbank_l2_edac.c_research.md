# Research: sources/linux/drivers/edac/highbank_l2_edac.c

## Purpose
This is a small platform EDAC driver for Calxeda Highbank L2 cache ECC events. It registers an EDAC device controller, maps the L2 error-clear registers, and translates single-bit and double-bit interrupts into EDAC corrected/uncorrected device events.

## Important APIs/Data Structures
- `struct hb_l2_drvdata`: private MMIO base plus separate IRQ numbers for single-bit and double-bit events.
- `highbank_l2_err_handler()`: shared IRQ handler for both ECC interrupt lines.
- `highbank_l2_err_probe()` / `highbank_l2_err_remove()`: platform driver lifecycle.
- OF match table `hb_l2_err_of_match`.

## Control Flow
Probe allocates an `edac_device_ctl_info`, opens a devres group, acquires the memory resource, maps the registers, fills device naming from OF match data, registers the EDAC device, and requests two IRQs. At runtime, the interrupt handler distinguishes the CE versus UE IRQ by comparing the current IRQ number against cached `sb_irq` and `db_irq`, clears the corresponding hardware interrupt bit with `writel(1, ...)`, and reports the event through `edac_device_handle_ce()` or `edac_device_handle_ue()`. Remove simply unregisters the EDAC device and frees the control object.

## Dependencies
- Platform-device and OF matching infrastructure.
- MMIO and interrupt APIs.
- EDAC device-layer APIs from the core and internal declarations from `edac_module.h`.

## Integration Points
- Uses the EDAC device class rather than EDAC MC because the target is an L2 cache block, not system DRAM.
- Binds through the DT compatible `calxeda,hb-sregs-l2-ecc`.

## Risks
- The driver assumes distinct IRQ lines for corrected and uncorrected events.
- Error detail is minimal: the EDAC report has only controller identifiers, not address/syndrome data.
- Probe has an early return path after allocation if `devres_open_group()` fails, which leaves the allocated EDAC object to the caller path only if not handled externally.

## Test/Build Signals
- Presence of `module_platform_driver` and an OF match table are the main build/integration signals.
- Runtime validation is straightforward: IRQ arrival should increment EDAC device counters.
- No self-tests or debug injection hooks are present.
