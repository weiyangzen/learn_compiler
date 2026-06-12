# Research: sources/linux/drivers/ata/ahci_da850.c

## Purpose
`ahci_da850.c` is the TI DaVinci DA850 AHCI platform driver. It supplements the generic platform driver with DA850-specific PHY-control register programming, reference-clock multiplier calculation, and reset workarounds for direct-attached devices and unstable hardreset behavior.

## Important APIs/Data Structures
- `ahci_da850_calculate_mpy()`: converts the external reference clock into the encoded PHY multiplier value used by the DA850 SATA PHY.
- `da850_sata_init()`: writes the PHY control word into the vendor-specific port PHY control register after enabling the SATA clock receiver.
- `ahci_da850_softreset()`: retries softreset with `pmp = 0` when PMP-capable probing breaks direct-attached drives.
- `ahci_da850_hardreset()`: retries hardreset several times because clocking changes on the SoC can make initial link bring-up unstable.
- `ahci_da850_port_ops`: inherits from `ahci_platform_ops` and overrides soft/hard reset behavior.

## Control Flow
Probe gets generic AHCI resources, then checks whether both functional and reference clocks were discovered. If the generic bulk-clock acquisition did not find both, the driver rebuilds the clock list explicitly with IDs `fck` and `refclk`. It derives the PHY multiplier from the reference clock, enables generic resources, maps a second MMIO resource containing the power-down register, programs the SATA PHY via `da850_sata_init()`, and activates the host with the DA850-specific port ops.

At runtime the interesting flow is reset handling. Softreset first tries the normal PMP-derived reset and falls back to non-PMP when the direct-attached drive quirk returns `-EBUSY`. Hardreset loops up to `HARDRESET_RETRIES` while the link remains offline.

## Dependencies
- Generic AHCI platform helpers for resources and host activation.
- Linux clock framework, especially explicit `devm_clk_bulk_get()` for `fck` and `refclk`.
- libata reset helpers: `sata_srst_pmp()`, `ahci_do_softreset()`, `ahci_do_hardreset()`, `ahci_check_ready()`.

## Integration Points
- Uses the common `ahci_host_priv` MMIO mapping from `ahci_platform_get_resources()`.
- Overrides only reset operations while leaving data path, IRQ handling, and PM to the generic platform layer.
- Depends on a second platform memory resource for the power-down/clock-receiver register block in addition to the AHCI MMIO resource.

## Risks
- If the reference clock is missing or not divisible into one of the supported multiplier encodings, probe fails.
- The direct-attach-versus-PMP workaround is heuristic; a controller behavior change could alter the error signature.
- Hardreset retry masks transient PHY issues, which helps stability but can hide deeper clock/PLL misconfiguration during bring-up.

## Test/Build Signals
- Build and registration are driven by `module_platform_driver(ahci_da850_driver)` and the `ti,da850-ahci` OF match table.
- PM reuses `ahci_platform_suspend`/`ahci_platform_resume` through `SIMPLE_DEV_PM_OPS`.
- Runtime success signals are correct clock discovery, valid MPY calculation, successful vendor PHY programming, and stable post-reset link detection.
