# Research: sources/linux/drivers/spmi/spmi-pmic-arb.c

## Purpose
This file implements the Qualcomm SPMI PMIC Arbiter platform driver. It registers one or more SPMI controllers, translates SPMI read/write commands into PMIC arbiter register transactions, and exposes PMIC peripheral interrupts through a Linux IRQ domain.

## Important APIs/Data Structures
`struct spmi_pmic_arb` stores global arbiter register bases, hardware version operations, execution environment, and per-bus pointers. `struct spmi_pmic_arb_bus` stores per-SPMI-bus register windows, APID/PPID maps, IRQ domain, controller, and locking. `struct pmic_arb_ver_ops` abstracts version-specific resource discovery, APID mapping, command formatting, offsets, and interrupt register locations. Important callbacks are `pmic_arb_cmd()`, `pmic_arb_read_cmd()`, `pmic_arb_write_cmd()`, IRQ-chip callbacks in `pmic_arb_irqchip`, and probe/remove through `spmi_pmic_arb_driver`.

## Control Flow
`spmi_pmic_arb_probe()` maps the `core` region, reads `PMIC_ARB_VERSION`, chooses v1/v2/v3/v5/v7/v8 operations, validates `qcom,channel` and `qcom,ee`, then registers bus child nodes. `spmi_pmic_arb_bus_init()` allocates a devm SPMI controller, maps per-bus `cnfg` and `intr` regions, initializes APID tables, creates the IRQ domain, installs the chained IRQ handler, and calls `devm_spmi_controller_add()`. SPMI transfers format an opcode, resolve an APID-backed channel offset, write command/data registers, and poll status until done. Interrupts enter `pmic_arb_chained_irq()`, scan owner/status registers, map APID/SID/PER/IRQ tuples to Linux IRQs, and dispatch with `generic_handle_irq()`.

## Dependencies
The driver depends on the SPMI core, platform devices, device tree resources and interrupts, irqdomain/chained IRQ APIs, MMIO accessors, bitfield helpers, and Qualcomm PMIC arbiter hardware layout. It also relies on SPMI command constants from `<linux/spmi.h>`.

## Integration Points
The file is the controller backend used by `spmi.c` clients through `struct spmi_controller` callbacks. Device tree supplies compatible strings, register regions, execution environment properties, bus child nodes, and `periph_irq`. PMIC child drivers consume the generated SPMI devices and their interrupt specifiers through the IRQ domain.

## Risks
Version-specific offsets and ownership tables are fragile; a wrong hardware version, register region, or APID count can route commands to the wrong peripheral. Writes are rejected when the current EE is not the APID write owner, so board descriptions must match firmware ownership. Interrupt handling depends on APID min/max bounds learned during translation; missing interrupt mappings can cause cleanup writes or bad IRQ handling. Transfer polling uses a fixed timeout and reports hardware `DENIED`, `FAILURE`, and `DROPPED` states as errors.

## Test/Build Signals
Build with the Qualcomm PMIC arbiter driver and SPMI core enabled. Runtime validation should cover v1/v2/v5/v7/v8 compatible layouts, multi-bus child nodes, SPMI read/write and zero-write paths, write-denial cases, IRQ translation from four-cell interrupt specifiers, wake/type/mask/unmask IRQ operations, and probe/remove cleanup of chained handlers and domains.
