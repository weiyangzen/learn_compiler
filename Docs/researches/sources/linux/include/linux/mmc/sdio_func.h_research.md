# Research: sources/linux/include/linux/mmc/sdio_func.h

## Purpose
This header defines the SDIO function-device abstraction and public SDIO function-driver API. It connects SDIO card enumeration with the Linux device/driver model and exposes register and memory I/O helpers.

## Important APIs/data structures
- `sdio_irq_handler_t` is the function interrupt callback type.
- `struct sdio_func_tuple` stores unknown CIS tuples as a linked list with variable-length data.
- `struct sdio_func` stores parent card, device object, IRQ handler, function number, class/vendor/device IDs, block-size limits, enable timeout, sysfs-present state, DMA scratch buffer, revision/info strings, and private tuples.
- `struct sdio_driver` stores driver name, ID table, probe/remove/shutdown callbacks, and embedded `device_driver`.
- Matching macros `SDIO_DEVICE()` and `SDIO_DEVICE_CLASS()` build `sdio_device_id` table entries.
- Driver registration macros/functions include `sdio_register_driver()`, `__sdio_register_driver()`, `sdio_unregister_driver()`, and `module_sdio_driver()`.
- I/O APIs include host claim/release, function enable/disable, block size, IRQ claim/release, alignment, byte/word/long reads/writes, FIFO/fixed-address block reads/writes, function-0 access, PM flag access, and retune hold/release helpers.

## Control flow
SDIO core enumerates functions, creates `sdio_func` devices, marks them present, and matches them to `sdio_driver` ID tables. Drivers claim the host before serialized operations, enable the function, configure block size and IRQs, perform CMD52/CMD53-backed I/O through helper APIs, and release resources on remove or shutdown.

## Dependencies
The header includes device model and module device table support plus `mmc/pm.h`. It forward-declares `mmc_card` and `sdio_func` while relying on `sdio_device_id` from mod_devicetable.

## Integration points
It integrates SDIO with the Linux driver model, `card.h` card/function arrays, `sdio.h` protocol registers, `host.h` SDIO IRQ and PM capability state, and module registration infrastructure.

## Risks
Drivers must claim the host around I/O where required or race with other functions/core operations. IRQ handlers and retune hold/release pairs must be balanced. Function-0 access is restricted and may depend on card quirks. Block size and alignment choices affect performance and correctness for CMD53 transfers.

## Test/build signals
Build SDIO function drivers and module registration users. Runtime coverage should include driver probe/remove, sysfs presence, host claim nesting, function enable/disable, IRQ claim/release, byte and block I/O, function-0 access, PM flag negotiation, and retune suppression around fragile transfers.
