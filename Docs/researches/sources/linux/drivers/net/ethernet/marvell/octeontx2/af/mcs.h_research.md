# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mcs.h

## Purpose

`mcs.h` is the shared interface for the Marvell MCS MACsec driver. It defines MCS constants, interrupt bit assignments, resource ownership structures, hardware capability state, the central `struct mcs`, the hardware-variant operations table, MMIO access helpers, and the API surface consumed by the RVU mailbox layer and hardware-specific MCS implementations.

## Important APIs and Data Structures

- `struct mcs` is the driver state: BAR mapping, PCI/device pointers, `struct hwinfo`, TX/RX resource maps, PF/VF interrupt data, MCS ID, ops table, RVU back-pointer, active TX SA shadow state, and bypass flag.
- `struct hwinfo` captures per-platform resource sizes, LMAC count, block count, active LMAC bitmap, X2P interfaces, and the IP interrupt vector.
- `struct mcs_rsrc_map` groups resource bitmaps and ownership maps for flow IDs, SecY, SC, SA, flow-to-SecY mapping, and control-packet rules.
- `struct mcs_ops` abstracts variant-specific capability setup, parser configuration, SA map programming, flow-to-SecY mapping, and BBE/PAB interrupt handling.
- `struct mcs_intr_event` and `struct mcs_intrq_entry` are the interrupt notification payload and queued work item passed to RVU mailbox notification code.
- Inline `mcs_reg_write()` and `mcs_reg_read()` wrap 64-bit MMIO accesses against `mcs->reg_base`.

## Control Flow

- The header itself has no runtime control flow, but it defines the contracts that drive `mcs.c`, `mcs_cnf10kb.c`, and `mcs_rvu_if.c`.
- Probe-time code fills `struct hwinfo`, selects `struct mcs_ops`, allocates each `struct mcs_rsrc_map`, and later RVU handlers call the declared functions to program hardware.
- Interrupt flow uses `struct mcs_intr_event` from hardware handlers to mailbox workqueue code, where PF/VF masks in `struct mcs_pfvf` filter notifications.

## Dependencies

- Includes `<linux/bits.h>` for `BIT_ULL()` and `GENMASK_ULL()` use.
- Includes `rvu.h`, which supplies mailbox request/response types, `struct rsrc_bmap`, `enum mcs_direction`, statistics structs, and MCS mailbox payload structures used in prototypes.
- Declares `extern struct pci_driver mcs_driver`, tying the header to Linux PCI driver registration from the wider AF driver.

## Integration Points

- `mcs.c` implements the generic APIs and CN10K-B-specific functions declared here.
- `mcs_cnf10kb.c` implements the CNF10K-B-specific functions and returns a `struct mcs_ops`.
- `mcs_rvu_if.c` consumes the public MCS APIs from mailbox handlers and implements `mcs_add_intr_wq_entry()`.
- `mcs_reg.h` register macros assume call sites have a `struct mcs *mcs`, matching this header's MMIO helper design.

## Risks

- The public prototypes expose raw resource IDs and directions without embedding range validation, so correctness depends on each caller.
- `MCS_MAX_PFS` fixes `pf_map` at 128 entries; code that maps PCIFUNC values must remain within this logical limit.
- The `mcs_ops` callbacks are mandatory for hardware variants; a partially initialized ops table would crash in probe or mailbox paths.
- `struct hwinfo` stores several counts as `u8`, while SA entries are `u16`; new hardware with larger counts would require type review.
- Header coupling to `rvu.h` makes this not a small standalone MCS interface; changes in mailbox payload structures can force recompilation and API updates here.

## Test and Build Signals

- Compile coverage should verify every prototype matches implementations in `mcs.c`, `mcs_cnf10kb.c`, and `mcs_rvu_if.c`.
- Build signals include successful resolution of `struct rsrc_bmap`, `enum mcs_direction`, and all `mcs_*_req/rsp` types through `rvu.h`.
- Runtime signals for structures defined here are correct hardware capability reporting, resource ID allocation within advertised limits, and interrupt notification filtering by `intr_mask`.
