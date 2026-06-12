# Research: sources/linux/drivers/sh/intc/virq.c

## Purpose
Implements virtual IRQ subgroup support and enum-id lookup for SH INTC controllers. It lets one parent IRQ dispatch multiple virtual child IRQs based on subgroup status bits.

## Important APIs/Data Structures
Uses the global `intc_irq_xlate[INTC_NR_IRQS]`, `struct intc_virq_list`, and radix-tree tag `INTC_TAG_VIRQ_NEEDS_ALLOC`. Exported/internal APIs include `intc_irq_xlate_set`, `intc_irq_xlate_get`, `intc_irq_lookup`, `intc_subgroup_init`, and `intc_finalize`.

## Control Flow
Controller registration records physical IRQ translations. Subgroup initialization inserts pending subgroup entries into the controller radix tree and tags them for allocation. `intc_finalize` later scans tagged entries, allocates Linux IRQ descriptors, installs simple IRQ handlers and inherited chip data, stores subgroup test handles as handler data, links each VIRQ to the parent IRQ list, and installs a chained parent handler. At runtime the chained handler mask-acks the parent, tests each subgroup bit, dispatches active child IRQ descriptors, then unmasks the parent.

## Dependencies
Depends on radix trees, IRQ descriptor allocation, generic IRQ handling, internal register access functions, `intc_big_lock`, controller lists, and subgroup descriptors from `<linux/sh_intc.h>`.

## Integration Points
`core.c` populates translation entries and calls subgroup init. Drivers or platform code can call exported `intc_irq_lookup` by chip name and enum id. `virq-debugfs.c` reads the translation table for diagnostics.

## Risks
VIRQ allocation is deferred; early lookup returns `-1` if the radix entry is still tagged. Parent IRQ handler data is a manually allocated linked list with duplicate suppression but no explicit teardown here. Chained dispatch depends on subgroup status bits being readable through the encoded test handles. Exhausting IRQ descriptors stops further subgroup mapping.

## Test/Build Signals
Build with base INTC. Runtime tests should cover enum lookup before and after `intc_finalize`, subgroup allocation, chained parent dispatch, duplicate VIRQ suppression, debugfs mapping, and no-free-IRQ failure handling.
