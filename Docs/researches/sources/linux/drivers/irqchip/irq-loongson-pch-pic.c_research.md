# Research: sources/linux/drivers/irqchip/irq-loongson-pch-pic.c

## Purpose
This driver supports the Loongson PCH PIC, a 64-vector interrupt controller that routes PCH device IRQs into HT vectors. It creates a hierarchical domain over an HTVEC parent and handles vector assignment, masking, type selection, suspend/resume, and ACPI GSI lookup.

## Important APIs/Data Structures
`struct pch_pic` stores MMIO base, domain, HT vector base, vector count, GSI base, saved mask/polarity/edge registers, an indirection table, and an `inuse` counter. `pch_pic_irq_chip` controls mask, unmask, ack, affinity, and trigger type. `pch_pic_domain_ops` translates OF or ACPI fwspecs and allocates parent HTVEC interrupts.

## Control Flow
`pch_pic_init()` maps registers, initializes the table to `PIC_UNDEF_VECTOR`, reads hardware vector count, creates a hierarchy, resets route/vector/mask/clear/HTMSI registers, stores the instance globally, and registers syscore hooks once. Translation either uses OF hwirqs directly or subtracts ACPI `gsi_base`, then maps firmware hwirqs through the local table. Allocation writes the HT vector ID into `PCH_INT_HTVEC`, allocates the parent vector, and installs a level handler. Type changes program edge and polarity registers and switch the flow handler when needed.

## Dependencies
It depends on hierarchical irqdomains, OF/ACPI parsing, Loongson cascade declarations, raw spinlocks, syscore PM, and parent HTVEC domains.

## Integration Points
OF compatible is `"loongson,pch-pic-1.0"`. ACPI exports `find_pch_pic()` and `pch_pic_acpi_init()`, and id 0 triggers parsing of LPC PIC child entries.

## Risks
The table maps allocated logical hwirqs to hardware bits; mistakes in reuse or GSI matching can route to the wrong vector. `nr_pics` has no explicit bounds check. Resume resets the whole controller before restoring selected registers, so vector table programming must remain consistent.

## Test/Build Signals
Signals include valid parent HTVEC allocation, correct GSI-to-PIC discovery, level and edge type behavior, LPC cascade creation, and suspend/resume retaining mask, edge, and polarity state.
