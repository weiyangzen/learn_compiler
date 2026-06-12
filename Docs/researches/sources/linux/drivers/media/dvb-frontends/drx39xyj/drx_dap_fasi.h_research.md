# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drx_dap_fasi.h

## Purpose

`drx_dap_fasi.h` defines compile-time configuration and address/flag macros for the DRX Data Access Protocol Fast Access Sequential Interface. FASI is the I2C-oriented register access protocol used by the DRX driver, supporting short and long register address formats and single- or multi-master transfer behavior.

## Important APIs/Data Structures

The file defines default compile switches for `DRXDAPFASI_LONG_ADDR_ALLOWED`, `DRXDAPFASI_SHORT_ADDR_ALLOWED`, `DRXDAP_SINGLE_MASTER`, `DRXDAP_MAX_WCHUNKSIZE`, and `DRXDAP_MAX_RCHUNKSIZE`, with preprocessor checks enforcing valid combinations and minimum chunk sizes.

Public protocol flags include read-modify-write, broadcast, clear-CRC, single-master, multi-master, mode masks, and full flag masks. Address helper macros extract block, bank, and offset fields and test whether an address can use short format, requires long format, or has an oversized offset.

## Control Flow

All control flow is preprocessor validation. Invalid combinations stop compilation with `#error`; valid combinations produce macros consumed by the FASI implementation. Runtime code uses the generated constants to encode I2C command modes and choose short versus long register addressing.

## Dependencies

The header includes `drx_driver.h`, mainly to align with the broader DRX DAP configuration values. It assumes the actual data-access functions are implemented elsewhere and consume these macros.

## Integration Points

DRX access-protocol code includes this header to determine maximum transfer chunk sizes, addressing capabilities, single/multi-master behavior, and FASI flag layout. The generic DRX access function table in `drx_driver.h` is the higher-level consumer contract for these low-level protocol rules.

## Risks

Changing chunk-size or addressing defaults can break I2C transactions against hardware that expects a specific packet format. The minimum write chunk size depends on short/long addressing and master mode, so edits must keep the preprocessor matrix consistent. Address format macros encode hardware bit layout and should not be treated as generic arithmetic helpers.

## Test/Build Signals

Build signals include successful preprocessing under default settings and under any intended override configuration. Negative compile tests can intentionally set invalid chunk sizes or disable both address modes to confirm `#error` protection. Runtime signals come indirectly through successful DRX register reads/writes over FASI.
