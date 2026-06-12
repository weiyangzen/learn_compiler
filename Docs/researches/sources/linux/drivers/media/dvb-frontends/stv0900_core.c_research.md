# Research: sources/linux/drivers/media/dvb-frontends/stv0900_core.c

## Purpose

`stv0900_core.c` is the main DVB frontend implementation for the STV0900 satellite demodulator. It owns shared chip state for one or two demodulator paths, performs I2C register access, initializes hardware from static tables, configures tuners and transport-stream output, runs custom DVB-S/DVB-S2/DSS search, reports frontend metrics, handles DiSEqC/tone operations, and exports `stv0900_attach()` to board drivers.

## Important APIs/Data Structures

- `int stvdebug` is a module parameter that gates `dprintk()` debugging from the private header.
- `struct stv0900_inode` is an internal linked-list node used to share one `struct stv0900_internal` between two frontend instances on the same I2C adapter/address.
- `find_inode()`, `append_internal()`, and `remove_inode()` manage that global internal-state list.
- `stv0900_write_reg()`, `stv0900_read_reg()`, `stv0900_write_bits()`, and `stv0900_get_bits()` are the low-level register and bit-field accessors used by the driver and declared for sibling STV0900 files in `stv0900_priv.h`.
- `stv0900_initialize()`, `stv0900_set_mclk()`, `stv0900_set_ts_parallel_serial()`, `stv0900_st_dvbs2_single()`, and `stv0900_init_internal()` implement the major hardware initialization phases.
- `stv0900_start_search()`, `stv0900_search()`, `stv0900_get_demod_lock()`, and calls to external `stv0900_algo()` form the tuning/search path.
- `stv0900_get_optim_carr_loop()` and `stv0900_get_optim_short_carr_loop()` select carrier-loop register values from tables in `stv0900_init.h`.
- Metric helpers read RF level, C/N, BER, SNR, uncorrected blocks, and lock status.
- `stv0900_ops` is the `struct dvb_frontend_ops` instance installed on every attached frontend.
- `stv0900_attach()` is the exported module entry point.

## Control Flow

Attach allocates `struct stv0900_state`, copies `stv0900_ops`, fills `struct stv0900_init_params` from `struct stv0900_config`, and calls `stv0900_init_internal()`. Internal initialization either reuses an existing shared chip object for dual demod mode or allocates one, writes the startup sequence and `STV0900_InitVal` table, applies cut-specific add-ons, configures rolloff, TS output, tuner mode/address/ADC settings, IQ swap, and master clock.

At runtime, DVB core calls `init()`, `search()`, `read_status()`, metric readers, DiSEqC/tone methods, `sleep()`, and `release()` through `stv0900_ops`. A search validates the requested symbol rate, optionally calls the board TS callback, configures MIS filtering, populates per-demod search fields in `struct stv0900_internal`, then delegates acquisition to `stv0900_algo()`. Search success is based on `STV0900_RANGEOK`, no internal error, and the populated `result[demod].locked` flag.

Register control follows a common pattern: high-level functions call `stv0900_write_bits()` with encoded labels from `stv0900_reg.h`; the helper extracts mask and shift, reads the register, modifies the masked bits, and writes the byte back. Whole-register operations use direct 16-bit addresses.

## Dependencies

The file depends on Linux kernel module, memory, sleep, I2C, and DVB frontend APIs. It includes `stv0900.h` for the public attach contract, `stv0900_reg.h` for register and field labels, `stv0900_priv.h` for private enums/state/prototypes, and `stv0900_init.h` for initialization and optimization tables. It also depends on helper allocation macros/functions such as `kmalloc_obj()` and `kzalloc_obj()` being available in the broader build environment. The acquisition algorithm `stv0900_algo()`, standard decoding `stv0900_get_standard()`, and signal-presence logic are declared in the private header but implemented outside this listed source file.

## Integration Points

The exported `stv0900_attach()` is the board-driver entry point. Tuner integration happens through `fe->ops.tuner_ops.set_frequency` and `set_bandwidth` for software tuners, and through STV0900 auto-tuner registers for `tuner_type == 3`. Transport-stream integration happens through default parallel/serial/DVB-CI register programming or board-supplied `ts_config_regs`, plus the board `set_ts_params()` callback. DVB core integration is via `dvb_frontend_ops` fields for custom search, lock/BER/SNR/strength/ucblocks, I2C gate control, DiSEqC master/burst/reply, tone, init, sleep, and release. Multistream capability is advertised when `chip_id >= 0x30`, and MIS filtering is controlled from `dtv_property_cache.stream_id`.

## Risks

The global `stv0900_first_inode` list has no visible locking, so concurrent attach/release paths could race if the surrounding DVB registration does not serialize them. Many I2C errors are logged but do not update a persistent error flag in the shown accessors, so later logic that checks `intp->errs` may miss failed transfers. Several loops poll hardware bits with busy waits or bounded sleeps, including DiSEqC FIFO handling, which can delay callers on faulty hardware. Register labels are assumed to encode address and mask correctly; a bad label can cause read-modify-write corruption. Search code accepts only a broad symbol-rate range but otherwise trusts cached DVB properties and board configuration. Shared internal state is reference-counted through `dmds_used`, so mismatched attach/release behavior can lead to leaks or premature frees.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_DVB_STV0900`, successful resolution of register labels from `stv0900_reg.h`, and an exported `stv0900_attach` symbol. Hardware smoke tests should verify attach on demod paths 0 and 1, chip ID reads, initialization table writes, master clock calculation, TS output for board TS modes and custom TS register lists, tuner set callbacks or auto-tuner register loading, and clean release of shared dual-demod state. Functional tests should cover DVB-S, DVB-S2, and DSS search, lock status transitions, BER/SNR/strength/ucblocks reads, MIS stream selection, DiSEqC command/burst/reply paths, 22 kHz tone toggling, and fallback behavior when I2C transfers fail.
