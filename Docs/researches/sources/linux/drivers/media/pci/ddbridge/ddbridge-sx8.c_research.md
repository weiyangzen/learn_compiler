# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-sx8.c

## Purpose
`ddbridge-sx8.c` implements the DVB frontend behavior for Digital Devices MAX SX8 MCI DVB-S/S2/S2X hardware. It maps DVB tuning requests to MCI commands and arbitrates shared tuner, demodulator, LDPC, and IQ-output resources.

## Important APIs/Data Structures
`struct sx8_base` extends `struct mci_base` with tuner use counts, gain modes, LDPC bitrate accounting, demod-use bitmaps, IQ mode, burst size, and direct mode. `struct sx8` extends `struct mci` with frontend state and cached signal info. The exported integration object is `const struct mci_cfg ddb_max_sx8_cfg`. Frontend ops include `release`, `read_status`, `tune`, `get_frontend_algo`, and resource setters.

## Control Flow
`set_parameters` stops any previous tune, derives IQ mode from `stream_id`, selects a modulation mask, and calls either `start` for normal DVB-S/S2 search or `start_iq` for IQ output. `start` locks shared tuner state, rejects incompatible IQ/direct/LDPC loads, chooses a free demod, enables tuner input if needed, configures IQ output when requested, and submits `MCI_CMD_SEARCH_DVBS`. `read_status` sends `MCI_CMD_GETSTATUS`, reads signal info, updates strength/CNR properties, and maps firmware states to DVB lock bits. `stop` stops the demod, disables IQ output, releases tuner/demod accounting, and resets state.

## Dependencies
It depends on DDBridge core structures, MMIO helpers, MCI command definitions, DVB frontend property cache, and firmware support for SX8 command IDs.

## Integration Points
`ddbridge-max.c` selects `ddb_max_sx8_cfg` for `DDB_TUNER_MCI_SX8`, and `ddbridge-mci.c` uses the config to allocate and initialize each frontend. DVB userspace tuning enters through standard frontend ops.

## Risks
Resource accounting is subtle: eight demods and four tuners share total LDPC capacity, per-demod capacity, and exclusive IQ mode. Errors after partial resource reservation must call `stop` to unwind. `bits_per_symbol` reduction depends on modulation masks and symbol rates. Stream ID values double as multistream and IQ-mode selectors, which can surprise callers.

## Test/Build Signals
Build requires MCI and DVB frontend definitions. Runtime signals include successful frontend registration as MaxSX8, MCI status commands without timeout, expected lock transitions, correct CNR/strength statistics, and `-EBUSY` only when resource limits are genuinely exceeded.
