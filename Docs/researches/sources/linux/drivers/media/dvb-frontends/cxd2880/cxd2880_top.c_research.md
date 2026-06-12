# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_top.c

## Purpose
This file is the Linux DVB frontend glue for the Sony CXD2880 SPI-connected DVB-T/DVB-T2 tuner-demodulator. It adapts the lower Sony integration, tuner-demod, monitor, and SPI device layers to `struct dvb_frontend_ops`, handling attach, initialization, tune, status, signal metrics, DVBv5 statistics, frontend parameter reporting, and release.

## Important APIs/data structures
- `struct cxd2880_priv` is the per-frontend state. It owns the embedded `struct cxd2880_tnrdmd`, SPI device wrappers, register I/O object, DVB-T and DVB-T2 tune parameter caches, the shared `spi_mutex`, cached lock status, and BER/PER measurement intervals.
- `cxd2880_attach()` is the exported integration entry point. It allocates state, installs `cxd2880_dvbt_t2_ops`, creates the CXD2880 SPI/register I/O stack, reads the chip id from SYS bank register `0xfd`, validates known CXD2880 ids, and stores the state in `fe->demodulator_priv`.
- `cxd2880_dvbt_t2_ops` advertises `SYS_DVBT` and `SYS_DVBT2`, frequency/capability ranges, and callbacks for init, sleep, tune, get frontend, metrics, status, and release.
- Metric helpers include `cxd2880_read_signal_strength()`, `cxd2880_read_snr()`, `cxd2880_read_ucblocks()`, and DVBv5-stat helpers for pre/post bit errors and block errors in both DVB-T and DVB-T2 modes.
- `cxd2880_set_ber_per_period_t()` and `_t2()` compute monitor periods after lock based on TPS/L1/PLP data and program CXD2880 measurement configuration values.

## Control flow
Attach creates SPI/register access and validates the chip but does not fully initialize the demod. `cxd2880_init()` later creates the tuner-demod object if needed, runs `cxd2880_integ_init()`, and applies a TS pin current config under `spi_mutex`.

Tuning enters through `cxd2880_tune()`. When `retune` is set, it calls `cxd2880_set_frontend()`, which clears DVBv5 statistics, maps `bandwidth_hz` to Sony bandwidth enums, fills either `dvbt_tune_param` or `dvbt2_tune_param`, sets `tnrdmd.sys`, and calls `cxd2880_dvbt_tune()` or `cxd2880_dvbt2_tune()` while holding the SPI mutex. The tune callback then polls status with a 200 ms delay.

`cxd2880_read_status()` dispatches to the DVB-T or DVB-T2 sync monitor, maps sync/lock bits to `FE_HAS_*`, and on the first carrier+lock configures BER/PER measurement periods. DVB-T2 additionally checks L1-post PLP availability before configuring periods. Each status read updates DVBv5 stats through `cxd2880_get_stats()`.

`cxd2880_get_frontend()` dispatches to DVB-T or DVB-T2 property readers. These query mode/guard, TPS or L1/PLP coding/modulation, spectrum sense, RF level, and SNR, translating Sony enums back into DVB property-cache values.

## Dependencies
- Linux DVB core types from `<media/dvb_frontend.h>` and kernel helpers such as mutexes, jiffies, `intlog2()`, and module export macros.
- Sony CXD2880 internal layers included by this file: `cxd2880_tnrdmd_*`, monitor headers, `cxd2880_integ.h`, SPI device/register I/O helpers, and driver version metadata.
- Board/platform code must supply `struct cxd2880_config` with a valid `spi_device` and shared SPI mutex.

## Integration points
- Exported symbol: `cxd2880_attach()`.
- The DVB core calls installed frontend ops: `.init`, `.sleep`, `.set_frontend`, `.tune`, `.read_status`, `.get_frontend`, `.read_*`, and `.release`.
- The file bridges DVB delivery systems (`SYS_DVBT`, `SYS_DVBT2`) to Sony's `CXD2880_DTV_SYS_*` and maps DVB property enums to/from Sony monitor enums.
- The measurement-period setup depends on demod monitor APIs being valid only after lock, so it is triggered from the status path rather than the tune request path.

## Risks
- All register access depends on correct `spi_mutex` usage. Any new monitor or config path must hold it consistently with existing code.
- BER/PER period arithmetic uses table indexes from monitor structs. Unexpected enum values could index fixed tables incorrectly if lower layers return out-of-range values.
- `cxd2880_attach()` declares `priv` as `static struct cxd2880_priv *priv;`, which is unusual for per-device allocation and increases review risk for multi-device behavior even though it is overwritten on each attach.
- `read_ber()` always returns zero; callers needing legacy BER must use DVBv5 stat fields or add a real implementation.
- DVB-T2 stream id is cast into `data_plp_id`; invalid or unset stream ids may produce failed PLP checks after lock.

## Test/build signals
- A successful build requires the CXD2880 internal headers and the SPI/DVB kernel APIs referenced by this file.
- Runtime attach success is signaled by valid chip id detection and the driver version log.
- Runtime tune health is visible through `read_status()` progressing to `FE_HAS_LOCK`, then DVBv5 stat fields becoming available for bit and block counters.
- Useful regression tests are compile coverage for both DVB-T and DVB-T2 paths, attach failure handling for bad chip id/SPI errors, and live or mocked monitor tests for bandwidth, PLP, TPS, metric, and stat mappings.
