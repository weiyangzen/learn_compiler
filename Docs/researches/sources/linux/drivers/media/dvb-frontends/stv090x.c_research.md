# Research: sources/linux/drivers/media/dvb-frontends/stv090x.c

## Purpose
`stv090x.c` implements the Linux DVB frontend driver for STMicroelectronics STV0900/STV0903 satellite demodulators. It supports DVB-S, DVB-S2, and DSS acquisition, transport-stream output setup, DiSEqC transmit/receive helpers, signal metrics, power management, and both legacy `stv090x_attach()` and I2C-driver probe paths.

The file is the executable half of the `stv090x` driver. It consumes the register map from `stv090x_reg.h`, the public board configuration from `stv090x.h`, and the private state/enum definitions from `stv090x_priv.h`.

## Important APIs/Data Structures
Important external-facing APIs are:

- `stv090x_attach(struct stv090x_config *config, struct i2c_adapter *i2c, enum stv090x_demodulator demod)`: allocates state, wires `dvb_frontend_ops`, performs shared-device setup, and returns a `struct dvb_frontend *`.
- The I2C driver entry points `stv090x_probe()` and `stv090x_remove()`, plus `stv090x_get_dvb_frontend()`, provide the platform-data based probe path.
- `stv090x_ops` exposes DVB frontend callbacks: `.init`, `.sleep`, `.search`, `.read_status`, `.read_ber`, `.read_signal_strength`, `.read_snr`, DiSEqC callbacks, `.set_tone`, and `.get_frontend_algo`.

Important internal data structures are:

- `struct stv090x_dev`: a linked-list node that shares one `struct stv090x_internal` across two demodulator paths on the same I2C adapter/address.
- Static lookup tables for C/N and RF level conversion: `stv090x_s1cn_tab`, `stv090x_s2cn_tab`, and `stv090x_rf_tab`.
- Static register-init tables for STV0900/STV0903 and cut-specific setup: `stv0900_initval`, `stv0903_initval`, `stv0900_cut20_val`, and `stv0903_cut20_val`.
- Carrier-loop tuning tables for DVB-S2 long/short frames and chip cut revisions.

Core local helpers include:

- Raw I2C register helpers: `stv090x_read_reg()`, `stv090x_write_regs()`, and `stv090x_write_reg()`.
- Demod-path aware register access through macros from `stv090x_priv.h`: `STV090x_READ_DEMOD()` and `STV090x_WRITE_DEMOD()`.
- Search/acquisition helpers: `stv090x_algo()`, `stv090x_delivery_search()`, `stv090x_start_search()`, `stv090x_blind_search()`, `stv090x_get_coldlock()`, `stv090x_get_dmdlock()`, `stv090x_sw_algo()`, and `stv090x_get_lock()`.
- Tracking/metric helpers: `stv090x_get_sig_params()`, `stv090x_optimize_track()`, `stv090x_read_per()`, `stv090x_read_signal_strength()`, and `stv090x_read_cnr()`.
- Device setup helpers: `stv090x_setup()`, `stv090x_init()`, `stv090x_ldpc_mode()`, `stv0900_set_tspath()`, `stv0903_set_tspath()`, and `stv090x_setup_compound()`.

## Control Flow
Attach/probe flow starts by allocating `struct stv090x_state`, copying the static frontend ops, setting default rolloff, and calling `stv090x_setup_compound()`. `stv090x_setup_compound()` either reuses an existing shared `stv090x_internal` for dual-demod operation or allocates a new one, initializes locks and hardware registers via `stv090x_setup()`, and publishes capabilities such as `FE_CAN_MULTISTREAM` for supported cuts.

Hardware setup stops demodulators, disables tuner mode and I2C repeaters, programs PLL and chip defaults, reads `STV090x_MID` to determine the cut revision, applies cut-2-or-newer defaults, configures ADC ranges, and resets internal blocks. Later `.init` wakes the selected path, sets LDPC single/dual mode, programs inversion/rolloff, calls tuner callbacks through the I2C gate, and configures the transport-stream path for STV0900 dual-output or STV0903 single-output hardware.

Search flow begins in `stv090x_search()`. It validates frontend properties, maps Linux delivery systems to the driver's internal `stv090x_delsys`, copies frequency and symbol rate, sets cold-search defaults, programs DVB-S2 PLS/MIS filtering, and calls `stv090x_algo()`.

`stv090x_algo()` is the main acquisition state machine. It resets TS hardware and demodulation, computes lock timeouts, configures blind or known-symbol-rate search parameters, opens the tuner I2C repeater, programs tuner gain/frequency/bandwidth, verifies tuner lock when supported, checks AGC/power, configures spectral inversion and rolloff handling, and selects DVB-S/DSS/DVB-S2 search mode through `stv090x_delivery_search()`. It then starts hardware search, waits for demodulator lock using blind, cold, or warm algorithms, falls back to software carrier-loop search for some cold-search failures, reads final signal parameters, optimizes tracking loops, releases/reset TS merger hardware, waits for FEC and TS FIFO lock, and initializes error counters.

Status and metrics flow reads demodulator status registers to synthesize `FE_HAS_*` flags. DVB-S2 lock requires packet delineator lock and TS FIFO line-ok, while DVB-S/DSS requires Viterbi lock and TS FIFO line-ok. PER/BER-like reporting uses hardware error counters and resets them after reading. Strength and C/N are table-interpolated from AGC/noise registers.

Power flow in `.sleep` and `.wakeup` is path-aware. Each demodulator powers down/up its ADC, DiSEqC block, packet-delineator clock, sampling clock, and Viterbi clock. Shared FEC/TS clocks and global standby are touched only when the peer path is also sleeping.

DiSEqC flow writes the path-specific transmit/receive control and FIFO registers. Message and burst senders configure mode, reset TX, precharge, wait for FIFO space, write payload bytes, then wait for transmitter idle.

## Dependencies
The file depends on Linux kernel I2C, DVB frontend, mutex, module, allocation, sleep, and logging APIs. It depends directly on:

- `stv090x.h` for `struct stv090x_config`, device/mode enums, transport-stream mode enums, and the exported attach prototype.
- `stv090x_priv.h` for `struct stv090x_state`, `struct stv090x_internal`, debug macros, register-field macros, search enums, and tuning-table structures.
- `stv090x_reg.h` for all register addresses and field offsets/widths.
- `stv6110x.h` only for tuner mode values passed through `tuner_set_mode()`.

Runtime dependencies are supplied by the board/tuner integration through function pointers in `struct stv090x_config`: tuner init/sleep/mode/frequency/bandwidth/status/gain/refclk accessors, optional tuner I2C locking, and GPIO setup publication.

## Integration Points
The primary integration point is the DVB subsystem through `struct dvb_frontend_ops`. Higher-level DVB code calls `.init`, `.search`, `.read_status`, metrics, DiSEqC, and `.sleep`; this driver translates those operations into STV090x register transactions and tuner callbacks.

The driver integrates with platform code either through `stv090x_attach()` or as an I2C driver named `"stv090x"` using `client->dev.platform_data`. Both paths share the same setup code and state model.

Dual-demod integration is handled by the global linked list keyed by I2C adapter and address. Two frontend instances for one STV0900 can share `struct stv090x_internal`, including master clock, cut revision, and locks.

Transport-stream integration is configured from `config->ts1_mode`, `config->ts2_mode`, `ts1_clk`, `ts2_clk`, and TEI flags. STV0900 supports two TS paths; STV0903 uses the first path.

## Risks
The code uses many hardware magic constants and cut-specific branches. Any register-map drift, undocumented chip behavior, or incorrect cut detection can break acquisition, TS output, DiSEqC, or metrics.

The global shared-device list has no explicit global lock. It relies on frontend attach/remove sequencing rather than concurrent attach/remove protection.

I2C gate handling uses a lock as a state-machine guard. Error paths mostly close the gate, but new code around tuner callbacks must preserve the gate-open/gate-close pairing.

Several helpers return `-1` rather than a specific negative errno, so callers generally treat failures as generic I/O errors. This can obscure root cause.

Search and tracking algorithms are timing sensitive and contain many `msleep()` polling loops. Changes to timeouts, register writes, or tuner bandwidth/frequency sequencing can cause false locks, long lock times, or missed low-symbol-rate signals.

Some writes in setup and tracking are intentionally not checked in every branch. Mechanical hardening could alter timing or expose failures differently, so it should be validated with hardware.

## Test/Build Signals
The build signal for this file is the DVB frontend object mapping `obj-$(CONFIG_DVB_STV090x) += stv090x.o`; the public header also gates `stv090x_attach()` on `CONFIG_DVB_STV090x`.

Compile coverage should include the module-enabled and module-disabled cases because the disabled path is a static inline stub in `stv090x.h`.

Hardware-oriented test signals are DVB scan/lock behavior for DVB-S, DVB-S2, and DSS; both demodulator paths on STV0900; STV0903 single-path operation; DiSEqC tone/message/burst operation; PLS and MIS filtering; transport-stream output in serial, parallel, and DVB-CI modes; sleep/wakeup with one or both paths active; and signal metric sanity against known RF inputs.

No in-tree unit tests are visible in these files. Meaningful regression testing requires at least compile testing plus hardware or emulated I2C/register testing.
