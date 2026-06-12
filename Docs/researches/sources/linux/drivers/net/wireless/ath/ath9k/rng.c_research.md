# Research: sources/linux/drivers/net/wireless/ath/ath9k/rng.c

## Purpose
`rng.c` registers supported ath9k hardware as a Linux `hwrng` source. It samples ADC observation data from AR9300 2.0-or-later PHY hardware, filters repeated/invalid values, and provides random bytes through the kernel hardware RNG framework.

## Important APIs/Data Structures
- `ath9k_rng_start(struct ath_softc *sc)` initializes `sc->rng_ops`, assigns a unique `ath9k_<n>` name, sets quality to `320`, and calls `devm_hwrng_register`.
- `ath9k_rng_stop(struct ath_softc *sc)` unregisters the RNG if active.
- `ath9k_rng_read(struct hwrng *rng, void *buf, size_t max, bool wait)` is the hwrng read callback.
- `ath9k_rng_data_read(struct ath_softc *sc, u32 *buf, u32 buf_size)` wakes the device, configures PHY observation selection, reads `AR_PHY_TST_ADC`, and returns accepted bytes.
- `ath9k_rng_delay_get(u32 fail_stats)` backs off read retries from 10 ms to 1000 ms to 10000 ms.
- State is stored in `struct ath_softc` fields `rng_ops`, `rng_name`, and `rng_last`.

## Control Flow
Startup exits if an RNG callback is already installed or if the hardware revision is older than AR9300 2.0. Reads loop until bytes are produced, nonblocking mode is requested, `max` is zero, or retry count exceeds 110. Full words are filled first; a partial trailing word is copied and scrubbed. The device is kept awake only during PHY register sampling.

## Dependencies
- Includes `<linux/hw_random.h>` and `<linux/kthread.h>`.
- Depends on `ath9k.h`, `hw.h`, and `ar9003_phy.h` for `struct ath_softc`, revision checks, power-save helpers, and PHY register macros.
- Uses kernel APIs `devm_hwrng_register`, `devm_hwrng_unregister`, `hwrng_msleep`, `container_of`, `memzero_explicit`, and `atomic_t`.

## Integration Points
- Called from ath9k device lifecycle code to expose or remove the RNG device.
- Uses ath9k power management (`ath9k_ps_wakeup`/`ath9k_ps_restore`) to safely access PHY registers.
- The hwrng framework calls back into `ath9k_rng_read` when userspace or kernel consumers request random data.

## Risks
- Entropy quality depends on ADC behavior and the filtering heuristic; repeated, zero, and `0xffff` values are rejected but no cryptographic conditioning is done here.
- Long blocking reads can sleep repeatedly and eventually return `-EIO` if no data arrives.
- Register sampling changes PHY observation selection, so it must remain compatible with other diagnostic or PHY users.

## Test/Build Signals
- Build requires hwrng support and AR9003 PHY register definitions.
- Runtime signals include creation of a named hwrng device, successful reads of nonzero byte counts, and no power-save/register-access warnings.
- On unsupported revisions, `ath9k_rng_start` should leave `sc->rng_ops.read` unset without error.
