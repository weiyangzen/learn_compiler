# Research: sources/linux/drivers/infiniband/hw/hfi1/qsfp.c

## Purpose

This file implements QSFP and generic I2C access for HFI1. It creates bit-banged Linux I2C adapters backed by HFI1 ASIC GPIO-like CSRs, provides locked I2C read/write wrappers, implements QSFP paged reads/writes, maintains a cached QSFP EEPROM image, exposes cable-info reads, detects module presence, decodes power class, and formats QSFP debug dumps.

## Important APIs/Data Structures

- `set_up_i2c()` allocates and registers two `hfi1_i2c_bus` adapters for ASIC QSFP chains.
- `clean_up_i2c()` unregisters and frees those adapters.
- `i2c_write()` and `i2c_read()` perform resource-checked generic I2C transfers.
- `qsfp_write()` and `qsfp_read()` implement SFF-8636 page selection and 128-byte boundary splitting.
- `one_qsfp_read()` acquires the QSFP chip resource, performs a read, and releases it.
- `refresh_qsfp_cache()` reads lower page 0 plus supported upper pages into `struct qsfp_data.cache`.
- `get_qsfp_power_class()`, `qsfp_mod_present()`, `get_cable_info()`, and `qsfp_dump()` provide decoded module state and diagnostics.
- `hfi1_qsfp_devtech` maps QSFP technology nibbles to human-readable strings.

## Control Flow

- `init_i2c_bus()` wires `i2c_algo_bit_data` callbacks to CSR-backed SDA/SCL set/get functions and registers the adapter with `i2c_bit_add_bus()`.
- GPIO callbacks model open-drain I2C by inverting output-enable bits: clearing OE releases a line high, setting OE drives it low, and reads first release the line then sample the input CSR.
- Generic `i2c_bus_read()` and `i2c_bus_write()` construct one- or two-message transfers depending on offset size encoded in the I2C address argument.
- Public `i2c_read()`/`i2c_write()` require the caller to hold the relevant chip resource; raw helpers do not check locks.
- QSFP reads/writes repeatedly select the target page through byte 127, delay after writes, split operations at 128-byte boundaries, and return the number of bytes transferred.
- `refresh_qsfp_cache()` invalidates the cache, checks module presence, reads page 0, conditionally reads optional upper pages based on paging/status bytes, then marks the cache valid.
- `get_cable_info()` serves SMA cable-info requests from the cache, zero-fills invalid or unsupported ranges, and refreshes dynamic monitor bytes directly from the module when the requested range overlaps them.
- `qsfp_dump()` formats selected vendor, technology, power, attenuation, serial/date/lot, and header bytes from the cache.

## Dependencies

- Linux I2C bit-banging APIs, PCI device parent pointers, delays, and allocation helpers.
- HFI1 CSR accessors and ASIC QSFP input/output-enable register definitions.
- QSFP offsets, masks, page sizes, and cache structure definitions from `qsfp.h`.
- HFI1 chip-resource helpers such as `acquire_chip_resource()`, `release_chip_resource()`, `check_chip_resource()`, `i2c_target()`, and `qsfp_resource()`.

## Integration Points

- `platform.c` uses QSFP cache refresh, read/write, power-class decoding, TX control, and module presence during SerDes tuning.
- MAD cable-info handling calls `get_cable_info()` to answer management queries.
- Debugfs calls `qsfp_dump()`, `i2c_read()`, and `i2c_write()` for diagnostics and manual access.
- Chip/link code can use `one_qsfp_read()` for quick status checks under resource locking.

## Risks

- I2C resource ownership is mandatory for public read/write operations; raw helpers are intentionally unsafe outside controlled callers.
- QSFP memory has a 256-byte page model but 128-byte read/write boundaries. Incorrect splitting can cross unsupported boundaries or read the wrong page.
- Cache validity is protected by `qsfp_lock`, but cache bytes themselves are refreshed outside that lock; consumers must respect `cache_valid` and higher-level resource ordering.
- Dynamic monitor values can become stale in the cache, so `get_cable_info()` performs direct reads for the monitor range and may return `-EAGAIN` on short reads.
- Module removal during reads can turn valid cache or transfer assumptions into `-ENODEV`, `-EIO`, or zero-filled results.

## Test/Build Signals

- Build signal: this file tracks Linux I2C adapter APIs and HFI1 ASIC data structure fields.
- Init signal: driver startup should register both `hfi1_i2c0` and `hfi1_i2c1` adapters or fail setup.
- QSFP signal: `refresh_qsfp_cache()` should mark cache valid for present modules and invalid/zeroed for absent or unreadable modules.
- Cable-info signal: requests inside cached pages should return cached data, out-of-range bytes should be zero-filled, and monitor-range requests should trigger a direct QSFP read.
- Debug signal: `qsfp_dump()` output should include power, technology, vendor, OUI, part, serial, date, and hex header lines when cache is valid.
