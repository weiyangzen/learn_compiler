# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen4.c

## Purpose
`ntb_hw_gen4.c` implements Intel Gen4/Gen5/Gen6 style NTB support for ICX, later SPR-like Gen4 revisions, GNR, and DMR device IDs handled by the common Intel NTB module. It provides Gen4 register descriptors, topology parsing, link control/training, B2B setup, memory-window translation with generation-specific alignment behavior, interrupt setup, debugfs reporting, and the Gen4 operation table.

## Important APIs/Data Structures
Static descriptors `gen4_reg`, `gen4_pri_reg`, `gen4_sec_xlat`, and `gen4_b2b_reg` map common Intel NTB state to Gen4 MMIO offsets. `gen4_init_dev()` is the initialization entry called from common probe. `intel_ntb4_ops` is the NTB operation table, reusing common memory-window count/address, link status, doorbell, and scratchpad helpers while overriding memory-window alignment/translation and link enable/disable.

Key functions include `get_ppd0()`, `gen4_poll_link()`, `gen4_link_is_up()`, `gen4_init_isr()`, `gen4_setup_b2b_mw()`, `gen4_init_ntb()`, `gen4_ppd_topo()`, `spr_ppd_topo()`, `ndev_ntb4_debugfs_read()`, `intel_ntb4_mw_set_trans()`, `intel_ntb4_link_enable()`, `intel_ntb4_link_disable()`, and `intel_ntb4_mw_get_align()`.

## Control Flow
Common probe selects this path for Gen4, Gen5, and Gen6 PCI IDs, assigns `intel_ntb4_ops`, initializes PCI resources, and calls `gen4_init_dev()`. Gen4 init sets the register descriptor, applies ICX errata flags, reads PPD1 from MMIO, decodes B2B USD/DSD topology using ICX or SPR masks, initializes NTB resources, disables the link initially, and initializes interrupts.

Link enable optionally programs LTR active/idle values unless the LTR erratum is set, enables BAR snoop controls, clears link disable, sets the PPD0 link-training bit at a generation-specific offset, verifies training started, and marks `dev_up`. Link disable clears snoop bits, disables the link, selects idle LTR when allowed, and clears `dev_up`.

Memory-window translation writes incoming base and limit registers, with ICX BAR-alignment erratum requiring BAR-size alignment and base-index programming. Non-erratum paths allow page alignment. The code verifies translation, limit, and optional base-index writes by readback.

## Dependencies
This file depends on `ntb_hw_intel.h` for common state and generation detection, `ntb_hw_gen1.h` for shared helpers and Xeon B2B address defaults, `ntb_hw_gen3.h` for shared Gen3 doorbell helper functions, and `ntb_hw_gen4.h` for Gen4 register definitions. It also uses Linux log2 helpers, MMIO, PCI, debugfs, interrupt, and NTB APIs.

## Integration Points
`ntb_hw_gen1.c` dispatches probe/remove and debugfs reads to this file for Gen4/5/6 IDs. The Makefile links it into `ntb_hw_intel.o`. NTB clients see `intel_ntb4_ops` after `ntb_register_device()`.

## Risks
Gen4+ topology parsing is split between ICX and SPR-style masks; wrong revision classification can reject devices or pick the wrong USD/DSD role. `get_ppd0()` returns `ULLONG_MAX` for unknown generations, so future IDs must be added carefully before link training uses the offset. ICX errata changes both alignment reporting and translation programming. Link bring-up depends on clearing link-disable and setting PPD0 link-training state in the correct order.

## Test/Build Signals
Build signals include `gen4_init_dev()`, `ndev_ntb4_debugfs_read()`, and `intel_ntb4_ops` resolving into the composite module. Runtime success includes valid B2B topology, debugfs Gen4 output, link-training bit accepted, link status updates from MMIO, and successful memory-window translation readbacks. Failure signals include `Link is not training`, invalid topology, alignment `-EINVAL`, or translation/base-index readback errors.
