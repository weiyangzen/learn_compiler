# Research: sources/linux/arch/loongarch/include/asm/acpi.h

## Purpose
This header defines the LoongArch architecture interface to the ACPI subsystem. It exposes architecture-specific ACPI limits, helper routines, and wakeup-address policy.

## Important APIs/Data Structures
Important items are `MAX_CORE_PIC`, `ACPI_TABLE_UPGRADE_MAX_PHYS`, the `acpi_os_ioremap` macro binding, and inline helpers `disable_acpi()`, `acpi_has_cpu_in_madt()`, and `acpi_get_wakeup_address()`. The file also pulls in SMP and suspend declarations that shape the broader ACPI integration.

## Control Flow
The runtime-relevant flow is limited to the inline helpers: they gate ACPI availability or report architecture-specific wakeup information to generic ACPI code. Most of the file is declarative, setting constraints and architecture hook bindings.

## Dependencies
It depends on `<asm/smp.h>` and `<asm/suspend.h>`, along with generic ACPI infrastructure that includes this header. Constants such as `ARCH_LOW_ADDRESS_LIMIT` must be defined consistently elsewhere in the architecture headers.

## Integration Points
This header is the architecture ACPI contract for platform enumeration, interrupt topology limits, and resume behavior on LoongArch. Build and runtime ACPI code both depend on these definitions.

## Risks
Incorrect MADT or wakeup assumptions can break CPU enumeration or suspend/resume. The `disable_acpi()` path is also a global architecture switch, so semantic drift there affects all firmware-discovered platform behavior.

## Test/Build Signals
Build coverage is indirect through ACPI-enabled LoongArch builds. Runtime signals include successful ACPI table parsing, correct CPU discovery from MADT, and proper resume vector handling.
