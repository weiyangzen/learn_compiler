# Research: sources/linux/drivers/media/dvb-frontends/stb0899_algo.c

## Purpose
`stb0899_algo.c` contains the acquisition algorithms for the STB0899 multistandard satellite demodulator. It implements DVB-S/DSS timing, carrier, data, and range search, plus DVB-S2 UWP/CSM/FEC acquisition, symbol-rate loop programming, carrier-loop programming, inversion retry, and post-lock parameter capture.

## Important APIs and Data Structures
- Exported entry points are `stb0899_dvbs_algo()`, `stb0899_dvbs2_algo()`, and `stb0899_carr_width()`.
- The file operates on `struct stb0899_state`, especially `state->internal`, `state->params`, and `state->config`.
- Important helpers include `stb0899_set_srate()`, `stb0899_first_subrange()`, `stb0899_search_tmg()`, `stb0899_search_carrier()`, `stb0899_search_data()`, `stb0899_check_range()`, `stb0899_dvbs2_init_calc()`, `stb0899_dvbs2_reacquire()`, `stb0899_dvbs2_get_dmd_status()`, and `stb0899_dvbs2_get_fec_status()`.
- Register access goes through helpers declared in `stb0899_priv.h`: `stb0899_read_reg()`, `stb0899_write_reg()`, `stb0899_write_regs()`, `STB0899_READ_S2REG()`, and `stb0899_write_s2reg()`.

## Control Flow
For DVB-S/DSS, `stb0899_dvbs_algo()` programs S1 symbol rate and loop parameters, resets the stream merger, sets acquisition timing/carrier detector registers, computes the first tuner subrange, and loops across subranges. Each subrange resets derotator state, tunes the RF frontend via config callbacks behind the I2C gate, waits for AGC/timing, searches or checks timing depending on symbol rate versus bandwidth, searches carrier, searches Viterbi data lock, validates frequency range, and either stores final frequency/FEC or advances to the next subrange. On lock it switches timing/carrier loops to tracking and tunes Viterbi/equalizer constants by puncture rate.

For DVB-S2, `stb0899_dvbs2_algo()` derives search/FEC lock timeouts from symbol rate, resets the stream merger, tunes RF, configures IF AGC, programs UWP/CSM/BTR/carrier acquisition parameters, applies current IQ inversion, triggers reacquisition, waits for demod and FEC lock, retries false locks by seeding carrier nominal frequency from measured offset, then retries with opposite spectrum inversion. On FEC lock it may switch CSM into manual/two-pass modes for selected QPSK pilot cases, slows equalizer updates, stores offset-adjusted frequency, recovered symbol rate, modcod, pilots, frame length, and updated inversion.

## Dependencies
This file depends on `stb0899_drv.h`, `stb0899_priv.h`, `stb0899_reg.h`, Linux `bitops.h`, `do_div`, `sign_extend32`, and sleep/time behavior. It also depends on tuner callback hooks in `struct stb0899_config`.

## Integration Points
`stb0899_drv.c` calls these algorithms from its `.search` callback after setting delivery mode, master clock, tuner bandwidth, AGC mode, and LDPC iteration scale. The algorithms in turn call back into the driver's I2C gate and register helpers and into board-provided tuner frequency/bandwidth functions.

## Risks
- Acquisition behavior is highly timing-sensitive; changing register reads, sleeps, or debug probes can affect lock behavior. The DVB-S path explicitly warns not to read status during acquisition.
- Many calculations use integer division and assume nonzero `master_clk`, `srate`, and config NCO parameters.
- DVB-S2 lock retry loops are bounded but can still take seconds at low symbol rates.
- Tuner callbacks are optional; missing callbacks reduce search accuracy and may leave internal frequency/bandwidth stale.
- Register programming sequences are hardware-specific and have little local validation beyond final lock status.

## Test and Build Signals
Build must compile with the STB0899 register macro set and exported prototypes in `stb0899_priv.h`. Runtime validation should cover DVB-S lock through `RANGEOK`, DVB-S2 lock through `DVBS2_FEC_LOCK`, low/high symbol-rate timeout branches, inversion retry, false-lock reacquire loops, tuner I2C gate transitions, and post-lock values returned later by `stb0899_get_frontend()`.
