# Research: sources/linux/drivers/misc/genwqe/card_sysfs.c

## Purpose
Defines GenWQE sysfs attributes exposed on the card device for card status, application identity, version, type, temperature, timers, base clock, bitstream selection, and reload requests.

## Important APIs/Data Structures
Exports `genwqe_attribute_groups[]` for `device_create_with_groups()`. Attributes include `status`, `appid`, `version`, `type`, `tempsens`, `freerunning_timer`, `queue_working_time`, `base_clock`, `curr_bitstream`, `next_bitstream`, and `reload_bitstream`. `genwqe_types[]` maps hardware type codes to strings.

## Control Flow
Read handlers obtain `struct genwqe_dev` through `dev_get_drvdata()` and read cached card state or MMIO registers through GenWQE helpers. `next_bitstream_store()` parses a partition number, updates `cd->softreset`, and writes `IO_SLC_CFGREG_SOFTRESET`. `reload_bitstream_store()` accepts only `1` and moves the card state to `GENWQE_CARD_RELOAD_BITSTREAM` if currently unused or used. `genwqe_is_visible()` hides PF-only attributes from VFs.

## Dependencies
Depends on Linux sysfs/device APIs, GenWQE MMIO helpers, card type and clock helpers from `card_utils.c`, and privileged/VF detection from the shared GenWQE core headers.

## Integration Points
The attribute group is passed by `card_dev.c` when creating the GenWQE device. Higher-level management tools can use these files to inspect bitstream identity and request reloads.

## Risks
Some attributes directly read PF-only registers and must remain hidden from VFs. `curr_bitstream` is documented as unreliable with old CPLD versions. `reload_bitstream_store()` changes driver state but does not itself perform the reload, so external recovery logic must observe the state.

## Test/Build Signals
Runtime signals are correct sysfs visibility on PF versus VF devices, readable identity/timer files, writable `next_bitstream` only with valid partitions, and `reload_bitstream` rejecting invalid states or values.
