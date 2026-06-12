# Research: sources/linux/drivers/parport/parport_mfc3.c

## Purpose

This file is the low-level parport driver for Amiga Multiface III expansion cards. It maps the card's MC6821 PIA registers to generic parport operations, handles shared Amiga port IRQs, probes Zorro devices, and registers up to five parport instances.

## Important APIs/Data Structures

- `MAX_MFC` limits supported cards to five, tracked in `this_port[]`.
- `pia(dev)` casts a parport base address to a `struct pia *`.
- `pp_mfc3_ops` is the parport operation table using MFC3 register accessors and generic IEEE 1284 fallback operations.
- `use_cnt` tracks shared IRQ registration across multiple cards.
- `dummy` is used for reads that clear interrupt bits or trigger required hardware side effects.

## Control Flow

- `parport_mfc3_init()` requires `MACH_IS_AMIGA`, iterates Zorro devices matching `ZORRO_PROD_BSC_MULTIFACE_III`, reserves the PIA memory region, initializes PIA data/control directions, resets the printer, registers a parport, requests the shared `IRQ_AMIGA_PORTS` interrupt once, stores the port, sets device/private data, and announces it.
- Data access reads or writes PIA port B; accesses also interact with `/STROBE` and IRQ clearing.
- Control translation maps generic parport SELECT/INIT/AUTOFD bits to PIA port A output bits; STROBE is hardware-handled.
- Status translation maps Busy, PaperOut, Selected, Ack, and Error input bits to parport status flags.
- The interrupt handler scans all registered MFC3 ports and forwards matching PIA CRB IRQs to `parport_generic_irq()`.
- Exit removes each registered port, frees the shared IRQ when the last user is gone, releases memory regions, and drops parport references.

## Dependencies

- `multiface.h` for `PIABASE`.
- MC6821 PIA definitions, Zorro bus APIs, Amiga hardware/interrupt headers, and generic parport APIs.
- Generic IEEE 1284 fallback operation functions from `ieee1284_ops.c`.
- Kernel delay, module, memory-region, and interrupt APIs.

## Integration Points

- Built through `PARPORT_MFC3`, which depends on Zorro support.
- Registers standard parport devices usable by higher-level parport clients.
- Shares the Amiga ports IRQ across all detected MFC3 cards and forwards events into the parport core.
- Associates each port with the owning Zorro device through `p->dev`.

## Risks

- IRQ handling scans global ports and uses the operation table pointer as shared IRQ `dev_id`, so registration/freeing depends on `use_cnt` staying correct.
- Several PIA accesses have side effects such as clearing IRQ bits or triggering strobe.
- Error cleanup during probe must release memory regions for failed cards while preserving already registered ports.
- Save/restore switches PIA data-direction register visibility and must restore register-select state carefully.
- The maximum-card limit silently stops probing after five ports.

## Test/Build Signals

- Build signal: requires Amiga, Zorro, MC6821, and parport support.
- Probe signal: each detected card logs `Multiface III port using irq`.
- Runtime signal: PIA CRB interrupt bit should cause `parport_generic_irq()` for the corresponding port.
- Cleanup signal: module exit should release each PIA memory region and free `IRQ_AMIGA_PORTS` only after the final registered port is removed.
