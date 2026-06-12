# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_demod.h

## Purpose

This header declares the virtual demodulator state and signal-quality configuration used by the vidtv demod I2C driver.

## Important APIs/Data Structures

- `struct vidtv_demod_cnr_to_qual_s` maps modulation and FEC combinations to CNR thresholds for acceptable and good signal quality.
- `struct vidtv_demod_config` carries probabilities for losing TS lock on low SNR and recovering lock on good SNR.
- `struct vidtv_demod_state` embeds a `dvb_frontend`, stores demod config, frontend status bits, and current tuner CNR.

## Control Flow

- The bridge supplies `vidtv_demod_config` as I2C platform data before probing the demod client.
- The demod driver allocates `vidtv_demod_state`, copies frontend ops into the embedded frontend, and stores runtime status/CNR there.
- Frontend operations update and read fields in this state.

## Dependencies

- DVB frontend UAPI and media frontend APIs.
- Implemented by `vidtv_demod.c` and consumed by `vidtv_bridge.c`.

## Integration Points

- Provides the bridge's typed view of demod state when retrieving frontend pointers from virtual I2C clients.
- Frontend lock and statistics reported to userspace originate from these fields.

## Risks

- The config structure is copied from I2C platform data; a mismatch between supplied data type and expected fields would corrupt probabilities.
- Signal thresholds are indexed by modulation/FEC/delivery-system combinations and may not cover every property cache combination.

## Test/Build Signals

- Compile signal is clean inclusion by bridge and demod files.
- Runtime signal is frontend status and DVBv5 statistics changing according to tune parameters and virtual tuner CNR.
