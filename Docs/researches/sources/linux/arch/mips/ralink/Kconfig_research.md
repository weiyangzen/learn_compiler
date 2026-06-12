# Research: sources/linux/arch/mips/ralink/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the MIPS Ralink/MediaTek SoC family. It selects SoC variants, interrupts, PCI capability, SMP/GIC support, and built-in DTBs for supported boards.

## Important APIs/data structures
- SoC choice symbols: `SOC_RT288X`, `SOC_RT305X`, `SOC_RT3883`, `SOC_MT7620`, `SOC_MT7621`.
- Helper symbols: `RALINK_ILL_ACC`, `IRQ_INTC`.
- DTB selection symbols like `DTB_RT2880_EVAL`, `DTB_MT7620A_EVAL`, and board-specific options.
- `select` relationships for capabilities such as `HAVE_PCI`, `MIPS_GIC`, `PCI_DRIVERS_GENERIC`, and `SOC_BUS`.

## Control flow
There is no runtime logic. During configuration, the user picks a SoC family and optionally a built-in DTB for non-MT7621 systems. Those choices determine which low-level platform files, interrupt model, and optional features are compiled.

## Dependencies
- Enclosed by `if RALINK`.
- Pulls in many generic subsystem options through `select`.

## Integration points
- Drives the object selection in `arch/mips/ralink/Makefile`.
- Determines whether the platform uses the legacy interrupt controller (`IRQ_INTC`) or GIC path, and whether PCI support sources are built.

## Risks
- Dense `select` usage can force subsystem combinations that are hard to override or audit.
- MT7621 is excluded from the DTB choice menu here, so it depends on external DTB provisioning.

## Test/build signals
- `.config` should clearly show the chosen SoC and any board DTB.
- The resulting object list and enabled interrupt/PCI support paths reflect these symbols directly.
