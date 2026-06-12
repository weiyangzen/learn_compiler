# Research: sources/linux/drivers/remoteproc/pru_rproc.c

## Purpose
This file implements TI PRU/RTU/Tx_PRU remoteproc support for PRU-ICSS and ICSSG blocks. It manages PRU client ownership, firmware selection, constant table programming, debugfs register/single-step access, firmware-specific PRUSS interrupt mappings, custom ELF loading for PRU memory spaces, and start/stop control of the PRU core.

## Important APIs/data structures
`struct pru_rproc` is the private state with PRU id, device, parent PRUSS pointer, rproc, PRU type data, mapped IRAM/control/debug regions, client node, firmware name, mapped IRQs, parsed interrupt map, register lock, debug state, event count, and saved GPMUX. `struct pru_private_data` identifies PRU/RTU/Tx_PRU type and K3 copy quirks. Exported APIs include `pru_rproc_get()`, `pru_rproc_put()`, and `pru_rproc_set_ctable()`.

## Control flow
Probe parses firmware name, allocates the rproc, installs custom load and parse callbacks, disables recovery and auto-boot, maps `iram`, `control`, and `debug` resources, derives PRU id from IRAM address, registers the rproc, and creates debugfs entries. Client drivers acquire exclusive use through `pru_rproc_get()`, which validates phandles, marks sysfs read-only, saves/sets GPMUX, and optionally overrides firmware. Parse firmware loads a resource table and preserves a `.pru_irq_map` section pointer. Start maps PRUSS interrupts from that section, writes the boot PC and enable bit, and clears temporary firmware pointers. Stop clears enable and disposes IRQ mappings.

## Dependencies
The driver depends on remoteproc core, PRUSS core APIs, PRUSS configuration APIs, IRQ domain mapping, debugfs, OF phandles, ELF helper functions, and the PRU-specific resource format in `pru_rproc.h`.

## Integration points
Device tree matches many TI PRU, RTU, and Tx_PRU compatibles. Client devices use `ti,prus`, optional `ti,pruss-gp-mux-sel`, and `firmware-name` properties. PRUSS interrupt mappings are discovered from firmware `.pru_irq_map` and translated via the sibling `interrupt-controller` node.

## Risks
Only one client may own a PRU at a time; leaks in get/put leave sysfs read-only and GPMUX modified. K3 IRAM copy requires 4-byte destination and size alignment, so incompatible firmware segment layout fails load. The `.pru_irq_map` pointer is valid only during parse/start and must not outlive firmware memory. PRU has separate instruction and data address spaces, so generic address translation intentionally exposes only data RAM to remoteproc clients.

## Test/build signals
Build with PRUSS, remoteproc, IRQ domain, debugfs, and ELF helpers. Runtime signals include successful exclusive acquisition/release, GPMUX restore, firmware parse with or without `.pru_irq_map`, IRQ mappings created and disposed, custom ELF load into IRAM/DRAM, debugfs register access while halted, and start/stop register writes.
