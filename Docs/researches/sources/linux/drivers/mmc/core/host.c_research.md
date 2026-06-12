# Research: sources/linux/drivers/mmc/core/host.c

## Purpose
Manages MMC host class devices. It allocates and frees `struct mmc_host`, parses firmware properties into host capabilities, validates capability combinations, registers hosts with the driver model, starts/stops scanning, and manages retuning state.

## Important APIs/Data Structures
- `mmc_host_class` is the class for `/sys/class/mmc_host/mmcN`.
- `mmc_alloc_host()` and `devm_mmc_alloc_host()` allocate initialized hosts with IDs, work items, timers, wakeup source, GPIO state, and conservative transfer limits.
- `mmc_add_host()`, `mmc_remove_host()`, and `mmc_free_host()` handle registration, scan startup, removal, and final release.
- Retuning helpers include `mmc_retune_enable()`, `mmc_retune_disable()`, `mmc_retune_hold()`, `mmc_retune_release()`, `mmc_retune_pause()`, and `mmc_retune()`.
- `mmc_of_parse()` and `mmc_of_parse_voltage()` translate firmware properties into caps, voltage masks, GPIOs, timing phases, and pwrseq setup.

## Control Flow
Host drivers allocate a host, fill host ops/capabilities, optionally call OF parsing helpers, and then call `mmc_add_host()`. Add validates capability combinations, adds the class device, registers an LED trigger, creates debugfs, and starts host scanning. Detection is handled by `core.c`. Remove stops the host, removes debugfs, deletes the class device, and unregisters the LED trigger. Final free cancels detect work, frees pwrseq, and drops the class-device reference. Retuning is requested by timers or CRC errors and performed before requests when needed, including HS400 to HS200 transitions.

## Dependencies
Uses Linux driver core, class devices, IDA, OF/device properties, LED triggers, wakeup sources, timers/workqueues, MMC slot GPIO, pwrseq, SDIO ops, and private core/crypto/host headers.

## Integration Points
Host-controller drivers call these exported APIs. The host class is registered from `core.c` init. Firmware bindings integrate through properties such as `bus-width`, `max-frequency`, card-detect/write-protect GPIOs, UHS/HS200/HS400 capability booleans, and power sequencing nodes.

## Risks
Capability validation must match electrical/protocol requirements; advertising HS400 without 8-bit bus or UHS without wide bus is corrected here. Retuning state is concurrency-sensitive and interacts with request submission and CQE. Host ID allocation uses OF aliases when present, so alias changes alter stable `/sys/class/mmc_host/mmcN` numbering.

## Test/Build Signals
Build should export host allocation, add/remove/free, OF parsing, voltage parsing, and retune helper symbols. Runtime signals include stable `mmcN` class devices, debugfs creation, card scan after add, clean remove/free with no delayed work left, parsed firmware capabilities reflected in host caps, and successful retuning in HS200/HS400 modes.
