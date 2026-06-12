# Research: sources/linux/drivers/media/dvb-frontends/si2165_priv.h

## Purpose

`si2165_priv.h` contains private constants for the Si2165-family demodulator driver: firmware file name, copied internal config shape, statistics period constants, and the register address map used by `si2165.c`.

## Important APIs/Data Structures

- `SI2165_FIRMWARE_REV_D` names the firmware blob for revision D chips.
- `struct si2165_config` mirrors platform data plus I2C address for private state.
- `STATISTICS_PERIOD_PKT_COUNT` and `STATISTICS_PERIOD_BIT_COUNT` define BER sampling periods.
- `REG_*` constants name chip mode, revision, PLL, init, AGC, DVB standard, IF shift, TPS/DVB-T, DVB-C equalizer, firmware DCOM, CRC, BER, FEC lock, TS output, RSSI, and parallel TS registers.

## Control Flow

This header has no runtime logic. The implementation uses the constants to power/init the chip, upload firmware, program DVB-T/DVB-C, collect BER/CNR, and configure TS output.

## Dependencies

It has no include dependencies of its own in this snapshot. It relies on consumers already having standard kernel integer and boolean types available.

## Integration Points

The only direct consumer is `si2165.c`. The firmware name also integrates with kernel firmware packaging via `MODULE_FIRMWARE`.

## Risks

Wrong register constants can break hardware programming in opaque ways. Several names include `UNKNOWN`, documenting incomplete reverse engineering. The private config duplicates the public platform data, so fields must stay aligned when the public interface changes.

## Test/Build Signals

Compilation of `si2165.c` validates symbol availability. Runtime signals include successful PLL/init, firmware upload and CRC, DVB-T/DVB-C register programming, TS output, and BER period behavior matching `STATISTICS_PERIOD_BIT_COUNT`.
