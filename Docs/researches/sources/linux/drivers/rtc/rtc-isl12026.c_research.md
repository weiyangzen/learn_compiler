# Research: sources/linux/drivers/rtc/rtc-isl12026.c

## Purpose
This file implements an I2C RTC driver for the Intersil ISL12026. It supports calendar time and exposes the chip's EEPROM as nvmem through a dummy I2C client at address `0x57`.

## Important APIs and Data Structures
- `struct isl12026` stores the RTC device and EEPROM dummy I2C client.
- `isl12026_rtc_ops` provides `.read_time` and `.set_time`.
- `isl12026_arm_write()` and `isl12026_disarm_write()` implement the two-step WEL/RWEL write-enable protocol.
- `isl12026_nvm_read()` and `isl12026_nvm_write()` expose 512 bytes of EEPROM with page-aware writes.

## Control Flow
Probe checks I2C functionality, allocates state, optionally forces PWR.BSW/SBIB bits from OF properties, creates the dummy EEPROM client, allocates the RTC, registers nvmem, and registers the RTC. Time set arms writes, sends a 10-byte command with BCD clock/calendar/Y2K fields, then disarms. Time read reads status first and warns on RTC or oscillator failure, then reads eight CCR bytes and decodes 12- or 24-hour format plus the century indicator. NVMEM reads and writes lock the RTC ops mutex, perform EEPROM-addressed I2C transfers, split writes on 16-byte page boundaries, and sleep for write completion.

## Dependencies
The driver depends on I2C core, RTC core, nvmem provider support, OF properties, BCD helpers, delays, and mutex locking through `rtc->ops_lock`.

## Integration Points
It binds to `isil,isl12026` or I2C ID `isl12026`. User space gets a basic RTC and an nvmem provider named `isl12026-` attached to the RTC. Optional OF properties `isil,pwr-bsw` and `isil,pwr-sbib` configure power behavior.

## Risks
The dummy EEPROM client must be unregistered in remove; probe failures after dummy creation rely on managed cleanup only for other resources. RTC writes require the status write-enable sequence; failure to disarm after errors can leave hardware state sensitive. NVMEM operations serialize with RTC ops through `ops_lock` but long EEPROM writes can block RTC operations. The driver logs oscillator/RTC failure but still returns decoded time.

## Test/Build Signals
Build with ISL12026 RTC and nvmem support. Runtime checks should cover status warning paths, set/read time including century/Y2K byte, PWR property updates, EEPROM nvmem reads, page-split writes, and dummy-client unregister on remove.
