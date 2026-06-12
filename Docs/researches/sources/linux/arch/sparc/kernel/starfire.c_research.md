# Research: sources/linux/arch/sparc/kernel/starfire.c

## Purpose
This file provides Starfire/E10000 platform support focused on interrupt translation. Starfire expands UPA identifiers beyond the encoding used on other Sun5 systems, so the kernel must translate interrupt-map addresses into board-local translation registers and remap target UPA IDs accordingly.

## Important APIs/data structures
- Platform flag: `int this_is_starfire`.
- Detection helper: `check_if_starfire()`.
- Translation state: `struct starfire_irqinfo` with `imap_slots[32]`, `tregs[32]`, `next`, `upaid`, `hwmid`.
- Setup/translation routines: `starfire_hookup(int upaid)`, `starfire_translate(unsigned long imap, unsigned int upaid)`.

## Control flow
- `check_if_starfire()` probes OpenPROM for `/ssp-serial`; presence marks the machine as Starfire.
- `starfire_hookup()` allocates a `starfire_irqinfo` node for a board, derives hardware MID encoding from `upaid`, computes the base of 32 translation registers, pre-populates slot state, and records existing nonzero mappings as reserved (`0xdeadbeaf` sentinel).
- `starfire_translate()` derives the bus hardware MID from the interrupt-map address, finds the matching `starfire_irqinfo`, selects an existing or free slot, writes the translated real UPA ID into the hardware translation register, and returns the slot index.

## Dependencies
- OpenPROM helpers for machine detection and fatal halts.
- UPA MMIO accessors `upa_readl()` and `upa_writel()`.
- SPARC platform header definitions from `<asm/starfire.h>` and related headers.

## Integration points
- Queried by broader SPARC interrupt-routing code when `this_is_starfire` is set.
- Supplies Starfire-specific IRQ translation state for platforms whose interrupt delivery path differs from standard sun4u.
- Interacts indirectly with timer and SMP logic through the platform-identification flag.

## Risks
- Uses fatal firmware halts/panics on allocation failure or missing translation metadata, which is appropriate for platform init but harsh.
- Slot allocation uses sentinel values and a simple first-fit scheme; exhausted slots become a panic path.
- Correctness depends on hardware address encoding and UPA-ID bit rearrangement being exact.

## Test/build signals
- Build signals are minimal and platform-specific.
- Runtime indicators include successful detection on Starfire hardware and absence of fatal “Cannot find irqinfo” or “Are you kidding me?” paths during interrupt setup.
- The `this_is_starfire` flag is also consumed by other SPARC64 code such as timer and xcall handling, so cross-subsystem behavior is a secondary validation signal.
