# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.h

## Purpose
`ngbe_hw.h` declares the ngbe-specific hardware helper API for EEPROM checksum, SFP power control, and reset.

## important APIs/data structures
Declared functions are `ngbe_eeprom_chksum_hostif()`, `ngbe_sfp_modules_txrx_powerctl()`, and `ngbe_reset_hw()`, all operating on `struct wx`.

## control flow
The header itself has no control flow. Probe, resume, reset, and link/power paths call the declared functions implemented in `ngbe_hw.c`.

## Dependencies
Consumers require `struct wx` from shared libwx type definitions. Implementations depend on ngbe register definitions in `ngbe_type.h`.

## integration points
`ngbe_main.c` and `ngbe_hw.c` use this header to keep ngbe hardware operations visible across compilation units.

## Risks
Prototype drift would break module build. Because reset is central to probe/resume, any signature change has broad impact in the ngbe PF driver.

## test/build signals
Successful ngbe compilation validates declarations. Runtime validation includes probe and resume paths invoking reset and checksum helpers successfully.
