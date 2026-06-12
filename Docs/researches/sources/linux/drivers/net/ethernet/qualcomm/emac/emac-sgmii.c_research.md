# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-sgmii.c

## Purpose
This file is the common SGMII layer for Qualcomm EMAC. It discovers the internal PHY from DT or ACPI, maps its MMIO resources, selects a SoC-specific initializer, wraps SGMII operation callbacks, configures autonegotiation, handles SGMII error interrupts, and coordinates PHY reset/reinitialization.

## Important APIs/Data Structures
- `emac_sgmii_config()` performs internal PHY discovery, resource mapping, operation selection, initial hardware init, autoneg setup, and IRQ discovery.
- `emac_sgmii_init/open/close/link_change/reset()` are thin wrappers around optional `struct sgmii_ops` callbacks.
- `struct sgmii_ops` instances `fsm9900_ops`, `qdf2432_ops`, and ACPI-only `qdf2400_ops` bind common open/close/link/reset logic to SoC init functions.
- `struct emac_match_data` carries ACPI child match results.
- Interrupt state uses `decode_error_count`, `SGMII_ISR_MASK`, and `DECODE_ERROR_LIMIT`.

## Control Flow
Probe-time `emac_sgmii_config()` locates the SGMII platform device through ACPI children or DT `internal-phy`, maps base and optional digital MMIO resources, calls the selected initializer, enables SGMII autonegotiation, captures an optional IRQ, and releases the child device reference. Open clears/disables interrupts and requests the SGMII IRQ. Link-up clears stale errors and enables the decode-error mask; link-down disables interrupts and synchronizes the IRQ. The ISR counts consecutive decode/code errors and schedules the adapter reset work when the limit is reached or IRQ clearing fails.

## Dependencies
It depends on Linux IRQ, I/O polling, ACPI, OF, platform-device, and MMIO APIs. It uses `emac.h`, `emac-mac.h`, and `emac-sgmii.h`, and it calls SoC initializers implemented in sibling files.

## Integration Points
`emac.c` calls `emac_sgmii_config()` during probe, `emac_sgmii_open()` during netdev open, `emac_sgmii_close()` during close/shutdown, and `emac_sgmii_reset()` from reset work. Link state updates from EMAC PHY/MAC code use `emac_sgmii_link_change()` to enable or quiesce internal PHY error interrupts.

## Risks
Error paths mix manual `ioremap()`/`iounmap()` and device references, so resource unwinding depends on each goto path being correct. `emac_sgmii_common_close()` frees `sgmii->irq` unconditionally after writing the mask; if no IRQ was assigned, the call path must avoid invalid IRQ usage. Interrupt recovery resets the whole EMAC after only two consecutive decode errors, which may be noisy on marginal links. ACPI revision matching silently ignores unknown `_HRV` values.

## Test/Build Signals
Build signals include successful compilation for OF and ACPI configurations. Runtime signals include proper handling of missing `internal-phy`, successful SGMII resource mapping, requested `"emac-sgmii"` IRQ when present, no repeated `"failed to clear SGMII irq"` messages, and link recovery through scheduled `emac_reinit_locked()`.
