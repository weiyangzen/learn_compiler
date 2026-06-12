# Research: sources/linux/drivers/char/agp/sis-agp.c

## Purpose
`sis-agp.c` is the AGPGART bridge driver for SiS chipsets. It supports both legacy SiS register programming and an AGP 3 generic path, plus a chipset-specific delayed-enable workaround for bridges that mis-handle immediate master programming after a rate change.

## Important APIs and Data Structures
- Configuration path: `sis_fetch_size()`, `sis_configure()`, `sis_cleanup()`, and `sis_tlbflush()`.
- SiS-specific enable workaround: `sis_delayed_enable()`.
- Driver-selection logic: `sis_get_driver()` adjusts the global `sis_driver` in place based on chipset IDs, module parameters, and reported AGP version.
- Probe/remove/resume are `agp_sis_probe()`, `agp_sis_remove()`, and `agp_sis_resume()`.
- Module parameters `agp_sis_force_delay` and `agp_sis_agp_spec` alter runtime behavior.

## Control Flow
- Probe requires AGP capability, allocates a bridge, reads AGP version/mode, and then calls `sis_get_driver()` to choose between legacy SiS operations and AGP 3 generic helpers.
- `sis_get_driver()` first swaps in `sis_delayed_enable()` for known broken chipsets or when forced by module parameter, then optionally replaces aperture-size/config/tlb functions with AGP 3 generic versions for newer chips.
- Legacy configure writes TLB control, GATT base, and aperture size to SiS-specific registers.
- `sis_delayed_enable()` performs capability negotiation like the generic path, programs each AGP device, and sleeps after touching the bridge device because some SiS hardware needs recovery time before masters are reconfigured.

## Dependencies
- Depends on AGP core helpers from `generic.c`, PCI config-space access, and a short sleep path from `<linux/delay.h>`.
- Uses global AGP version information through `get_agp_version()` and AGP 3 helper exports.

## Integration Points
- Integrates with the generic AGP core for all memory management and most mode negotiation.
- Integrates with AGP 3 shared helpers when `sis_get_driver()` determines the bridge should use the generic AGP 3 register model.

## Risks
- `sis_driver` is mutated at runtime rather than cloned per bridge, so behavior is global and depends on probe order.
- The delayed-enable workaround is hardware-specific and timing-sensitive.
- The AGP spec override parameter can force paths that disagree with hardware autodetection, which is useful for broken firmware but risky operationally.

## Test/Build Signals
- Runtime logs identify the SiS chipset and whether the delayed workaround is used.
- Resume success depends on calling the same `configure()` function that probe selected dynamically.
- There are no dedicated tests; the main signals are successful bridge registration and absence of AGP enable failures on affected chipsets.
