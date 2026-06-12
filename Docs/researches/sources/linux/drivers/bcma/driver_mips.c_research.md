# Research: sources/linux/drivers/bcma/driver_mips.c

## Purpose

This file implements BCMA support for Broadcom MIPS 74K cores. It determines boot flash source, initializes serial and NVRAM access early, computes CPU clock from PMU state, and assigns BCMA core interrupt lines onto MIPS interrupt inputs using chip-specific policies and quirks.

## Important APIs/Data Structures

- `enum bcma_boot_dev` classifies ROM, parallel flash, serial flash, and NAND boot sources.
- Exported/public helpers:
  - `bcma_core_mips_irq()`
  - `bcma_cpu_clock()`
  - `bcma_core_mips_early_init()`
  - `bcma_core_mips_init()`
- Internal helpers cover:
  - IRQ flag extraction and assignment (`bcma_core_mips_irqflag()`, `bcma_core_mips_set_irq()`)
  - debug dumping
  - boot-source detection (`bcma_boot_dev()`)
  - NVRAM initialization
  - specific silicon quirks (`bcma_core_mips_bcm47162a0_quirk()`, `bcma_core_mips_bcm5357b0_quirk()`)

## Control Flow

- `bcma_core_mips_early_init()` is idempotent. It initializes ChipCommon serial-port metadata and then chooses the appropriate flash window for `bcm47xx_nvram_init_from_mem()` based on detected boot source.
- `bcma_boot_dev()` infers boot media from ChipCommon revision/status bits or NS ROM state depending on chip family.
- `bcma_core_mips_irq()` reads the device’s out-of-band IRQ flag and scans the MIPS interrupt-mask registers to determine which interrupt line currently services that core.
- `bcma_core_mips_set_irq()` reassigns a core to a new interrupt line, clearing any old assignment and, if necessary, evicting another current user of the target line back to IRQ 0.
- `bcma_fix_i2s_irqflag()` applies a very specific quirk for BCM4716/4748 boards where the I2S core advertises an unusable out-of-band line.
- `bcma_core_mips_init()` runs early init, applies the I2S quirk, then programs per-chip IRQ routing tables for known Broadcom SoCs. Unknown chips fall back to preserving existing core IRQs and logging an error.
- `bcma_cpu_clock()` delegates to PMU clock helpers and fails loudly if no PMU exists.

## Dependencies

- Depends on the ChipCommon and PMU helpers from sibling files, public BCMA core definitions, optional BCM47xx NVRAM support, and serial core constants.
- Uses bus core enumeration helpers to find specific BCMA cores by ID/unit.

## Integration Points

- Acts as the BCMA bus’s CPU-facing initialization path on MIPS systems.
- Bridges ChipCommon-derived flash boot knowledge into BCM47xx NVRAM setup.
- Supplies per-core IRQ assignments that downstream BCMA clients rely on via `dev->irq`.

## Risks

- Chip-specific IRQ routing tables and quirks are brittle. Wrong routing can leave cores unusable or misinterrupting.
- Some quirks intentionally avoid reading certain DMP/OOB registers on broken revisions to prevent hangs; refactoring those safeguards incorrectly could deadlock the system.
- Unknown chips degrade to best-effort behavior with logged errors, which may not be enough for correct operation.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_DRIVER_MIPS`.
- Exported symbols and populated `core->irq` values are strong runtime signals.
- Debug logging from IRQ dumping is useful for validating routing on supported chips.
