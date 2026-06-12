# Research: sources/linux/arch/powerpc/platforms/fsl_uli1575.c

## Purpose
Implements Freescale-board-specific PCI quirks for the ULI M1575 southbridge family and related companion devices. It exists to repair interrupt routing, SATA/PATA class settings, RTC behavior, and discovery quirks that firmware leaves in poor states.

## Important APIs/Data Structures
Defines quirk handlers such as `early_uli5249()`, `quirk_uli1575()`, `quirk_final_uli1575()`, `quirk_uli5288()`, `quirk_uli5229()`, and HPCD-specific variants, all registered through `DECLARE_PCI_FIXUP_*`. The `uli_pirq_to_irq` table encodes PIRQ-to-8259 routing policy.

## Control Flow
During PCI enumeration, early/header/final fixups run at their assigned phases to unlock bridge registers, set bridge class codes, program interrupt routing, force native IDE/AHCI behavior, manipulate RTC alarm fields, and apply special HPCD handling. `uli_init()` later discovers whether the current PCI hierarchy includes a ULI-bearing Freescale root and can install controller exclusion behavior.

## Dependencies
Depends on the generic PCI quirk framework, Freescale PCI host-controller globals such as `fsl_pci_primary`, OF IRQ translation, and board-identification helpers like `machine_is(...)`. It also relies on legacy CMOS and i8259 semantics.

## Integration Points
These fixups run automatically inside the PCI core once the source file is linked, so other platform code generally consumes the repaired device state rather than calling into this file directly. It complements Freescale board support by making the southbridge behave like the rest of the platform expects.

## Risks
Quirks are guarded by board checks, but wrong gating can still misprogram unrelated hardware or fail to repair a valid target board. Because the file edits config bytes directly and manipulates IRQ routing and RTC registers, mistakes can create failures that appear far away from PCI enumeration.

## Test/Build Signals
Build signal is successful registration of all PCI fixups. Runtime signal is correct IDE/SATA class behavior, working interrupt routing through the ULI southbridge, valid RTC alarm setup, and stable enumeration on the named Freescale evaluation boards.
