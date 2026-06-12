# Research: sources/linux/drivers/misc/mei/hw-me.h

## Purpose
`hw-me.h` declares the standard ME hardware backend interface and its private configuration/data structures. It is the bridge between ME PCI/platform probe code and the shared MEI core.

## Important APIs/Data Structures
`struct mei_cfg` describes platform capabilities: firmware status register set, optional quirk probe, device kind string, DMA buffer sizes, firmware-version support, and TRC support. `struct mei_me_hw` stores backend-private state: configuration pointer, MMIO base, IRQ number, PG state, D0i3 support flag, host-buffer depth, firmware-status read callback, optional polling thread, polling wait queue, and active flag. `enum mei_cfg_idx` defines indices for platform configuration lookup. Public functions include `mei_me_get_cfg()`, `mei_me_dev_init()`, PG enter/exit helpers, IRQ handlers, and the polling thread.

## Control Flow
The header has no executable flow. Probe code selects a `mei_cfg` by enum index, initializes a device through `mei_me_dev_init()`, then wires IRQ or polling handlers from this header into the physical driver. Runtime PM can call the PG helpers.

## Dependencies
It includes Linux IRQ, PCI, and MEI headers plus `mei_dev.h` and `client.h`. It relies on `DMA_DSCR_NUM` from `hw.h` through the included MEI device definitions.

## Integration Points
`hw-me.c` implements all declarations. Probe code outside this subset is expected to fill `mem_addr`, `irq`, and `read_fws`, and then call shared lifecycle functions from `init.c`. The inline `mei_me_hw_use_polling()` influences interrupt enable/disable behavior in `hw-me.c`.

## Risks
`enum mei_cfg_idx` must stay synchronized with `mei_cfg_list[]` in `hw-me.c`. The private `to_me_hw()` cast assumes the hardware-private area is appended immediately after `struct mei_device`, as allocated by `mei_me_dev_init()`. Incorrect `read_fws` setup causes `mei_me_hw_config()` and firmware status sysfs reads to fail.

## Test/Build Signals
Compilation catches mismatched declarations with `hw-me.c`. Runtime validation is visible through probe success, correct device kind reporting, stable interrupt or polling mode, and working fw_status/trc sysfs attributes.
