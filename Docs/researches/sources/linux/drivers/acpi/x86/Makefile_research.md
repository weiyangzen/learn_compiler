# Research: sources/linux/drivers/acpi/x86/Makefile

## Purpose
This Makefile defines which x86-specific ACPI quirk objects are built and how they are grouped into the `acpi-x86.o` composite object versus standalone objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_ACPI) += acpi-x86.o` creates a built-in or modular aggregate for x86 ACPI helper code when ACPI is enabled.
- `acpi-x86-y += apple.o cmos_rtc.o s2idle.o utils.o` always includes those files in the aggregate.
- `acpi-x86-$(CONFIG_PCI) += lpss.o` adds `lpss.o` only when PCI support is enabled.
- `obj-$(CONFIG_X86) += blacklist.o` builds `blacklist.o` separately whenever x86 is enabled.

## Control Flow
There is no runtime control flow here; the file is purely build wiring. The main structural choice is that most x86 ACPI helpers are linked into a single `acpi-x86.o`, while `blacklist.o` remains an independent object.

## Dependencies
- `CONFIG_ACPI` gates the `acpi-x86.o` aggregate.
- `CONFIG_PCI` further gates inclusion of `lpss.o`.
- `CONFIG_X86` independently gates `blacklist.o`.

## Integration Points
- The linked object set determines which init hooks from these files become available to the ACPI subsystem on x86 kernels.
- The split build of `blacklist.o` suggests it participates in broader ACPI/x86 initialization outside the `acpi-x86.o` aggregation path.

## Risks
- Build-time omission of `lpss.o` under `!CONFIG_PCI` changes available LPSS quirks and device setup behavior.
- The aggregate object layout can hide link dependencies until configuration-specific builds are exercised.

## Test/Build Signals
- The file itself is the build signal: coverage requires testing at least `CONFIG_ACPI=y`, `CONFIG_X86=y`, and both `CONFIG_PCI=y` and `CONFIG_PCI=n` configurations to confirm object selection matches expectations.
