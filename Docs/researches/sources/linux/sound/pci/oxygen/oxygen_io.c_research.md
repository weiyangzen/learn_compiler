# Research: sources/linux/sound/pci/oxygen/oxygen_io.c

## Purpose
This file implements low-level port I/O helpers for Oxygen hardware registers plus protocol helpers for AC'97, SPI, two-wire/I2C, UART/MPU401, and EEPROM access.

## Important APIs/Data Structures
Exported APIs include `oxygen_read8/16/32()`, `oxygen_write8/16/32()`, masked write variants, AC'97 read/write/masked write, `oxygen_write_spi()`, `oxygen_write_i2c()`, UART reset/write helpers, and EEPROM read/write helpers. The important state is `chip->addr`, `chip->saved_registers`, `chip->saved_ac97_registers`, and `chip->ac97_waitqueue`.

## Control Flow
Simple register writes update hardware and the saved-register shadow. AC'97 writes retry up to five times and require two completed write indications; reads retry until two consecutive identical values are observed. SPI writes load data bytes, trigger the controller, then poll for idle. I2C writes program map/data/control after a short sleep. EEPROM operations trigger read/write and poll busy bits.

## Dependencies
The file depends on Linux I/O primitives, delays, scheduler wait events, ALSA core logging, MPU401 constants, and register definitions from `oxygen_regs.h`.

## Integration Points
All model files call these helpers instead of direct port I/O. The common init and PM paths rely on saved-register side effects for resume restoration. AC'97 mixer controls rely on the retry logic here to tolerate unreliable controller behavior.

## Risks
Bypassing these helpers would break resume shadows. AC'97 retry behavior is deliberately conservative but still logs timeouts and can return zero for failed reads. SPI/I2C helpers have fixed waits and no broad transaction validation, so hardware timing changes can affect reliability.

## Test/Build Signals
Build signal is exported-symbol resolution for dependent modules. Runtime signals include no AC'97/SPI/EEPROM timeout logs, successful codec initialization, and register state surviving suspend/resume.
