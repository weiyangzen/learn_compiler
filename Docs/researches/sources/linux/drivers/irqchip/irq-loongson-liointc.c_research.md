# Research: sources/linux/drivers/irqchip/irq-loongson-liointc.c

## Purpose
This file implements the Loongson Local IO Interrupt Controller. It maps 32 local IO IRQs, routes each source to parent CPU interrupt lines and boot CPU cores, supports polarity/edge configuration, and provides OF/ACPI cascade initialization toward HTVEC.

## Important APIs/Data Structures
`struct liointc_priv` owns the generic chip, per-parent handler data, per-core ISR pointers, a 32-byte routing cache, saved polarity/edge registers, and an LPC errata flag. `liointc_chained_handle_irq()` dispatches pending bits. `liointc_set_type()` configures edge and polarity registers. `acpi_irq_gc_ops` supplies a custom xlate that subtracts `GSI_MIN_CPU_IRQ`.

## Control Flow
`liointc_of_init()` determines hardware revision, maps the main resource, parses named parent IRQs `int0` through `int3`, reads `loongson,parent_int_map`, then calls `liointc_init()`. Initialization maps registers, optionally remaps per-core ISR resources for revision 2.0, creates a 32-entry domain, allocates a generic chip, disables all IRQs, programs default level mode, builds `map_cache` from parent maps and `loongson_sysconf.boot_cpu_id`, configures generic chip callbacks, and installs chained handlers. The handler reads the current core's ISR, optionally synthesizes the LPC errata IRQ, and forwards active bits.

## Dependencies
The file depends on Loongson CPU identity helpers, `loongson_sysconf`, generic IRQ chips, OF/ACPI parsing, chained handlers, and `irq-loongson.h` for ACPI child setup.

## Integration Points
`IRQCHIP_DECLARE` covers LIOINTC 1.0, 1.0a, and 2.0 compatibles. ACPI setup exports `liointc_acpi_init()` and parses HT PIC MADT entries, continuing the cascade into HTVEC.

## Risks
Several configuration arrays are file-global, so multiple instances would share parent state. Revision 2.0 ISR remapping tolerates missing optional cores but requires core 0. Errata handling intentionally blames IRQ 10, which can mask unrelated spurious causes.

## Test/Build Signals
Signals include successful generic chip allocation, valid parent maps, correct GSI translation under ACPI, no spurious storms, and suspend/resume restoring routing, polarity, edge mode, and mask cache.
