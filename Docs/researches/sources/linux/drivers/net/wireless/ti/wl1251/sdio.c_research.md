# Research: sources/linux/drivers/net/wireless/ti/wl1251/sdio.c

## Purpose
`sdio.c` is the wl1251 SDIO bus glue. It implements `wl1251_if_operations` for SDIO memory/ELP access, interrupt routing, runtime power hooks, and probe/remove registration with the MMC/SDIO core.

## Important APIs/Data Structures
The local bus-private structure is `struct wl1251_sdio`, holding `struct sdio_func *func` and cached `elp_val`. `wl1251_sdio_ops` supplies read, write, ELP read/write, reset, power, and dynamically assigned IRQ callbacks. Probe calls `wl1251_alloc_hw()` and `wl1251_init_ieee80211()`.

## Control Flow
Probe allocates wl1251 state, enables the SDIO function, sets block size, wires `if_priv`/`if_ops`, reads device-tree EEPROM and IRQ properties, chooses either dedicated line IRQ or SDIO function IRQ, initializes mac80211, stores driver data, and releases runtime PM usage. Remove reverses PM reference, frees IRQ/hardware/private data, releases SDIO IRQ, and disables the function.

## Dependencies
It depends on Linux MMC/SDIO APIs, runtime PM, OF IRQ parsing, mac80211 workqueue scheduling, and the wl1251 core allocation/init/free APIs.

## Integration Points
The wl1251 core accesses hardware through callbacks defined here. IRQ handlers queue `wl->irq_work` from `main.c`. Device tree controls EEPROM use and optional dedicated interrupt line.

## Risks
The shared static `wl1251_sdio_ops` is modified at probe time for IRQ style, which is risky if multiple devices with different IRQ modes coexist. ELP reads require RAW CMD52 behavior and depend on `elp_val` cache correctness. Error paths must balance SDIO host claims and runtime PM references.

## Test/Build Signals
Build requires SDIO and PM APIs. Runtime signs include successful function enable, selected IRQ mode log, ELP wake/read success, no SDIO memcpy errors, and clean remove without leaked IRQs.
