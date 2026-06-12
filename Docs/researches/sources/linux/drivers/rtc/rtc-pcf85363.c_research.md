# Research: sources/linux/drivers/rtc/rtc-pcf85363.c

## Purpose
This I2C driver supports NXP PCF85263 and PCF85363 RTCs. It provides calendar time, alarm 1 support, interrupt routing through INTA, quartz load capacitance configuration, and one or two NVMEM regions depending on the variant.

## Important APIs/data structures
`struct pcf85363` stores the RTC device and regmap. `struct pcf85x63_config` carries regmap limits and NVMEM count for PCF85263 versus PCF85363. `rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable. Two NVMEM implementations exist: single-byte `CTRL_RAMBYTE` access and larger `CTRL_RAM` block access.

## Control flow
Probe chooses variant config from OF match data, initializes regmap, allocates the RTC, applies quartz capacitance, sets RTC ops and 2000-2099 range, configures INTA output when IRQ or wakeup is requested, requests a threaded IRQ if present, sets alarm feature bits based on IRQ/wakeup availability, registers the RTC, and registers the configured NVMEM regions. Time read bulk-reads date/time registers beginning at hundredths and decodes BCD fields. Time set writes STOP and reset command bytes, writes the full time payload, then clears STOP. Alarm programming disables alarm IRQ, writes alarm 1 registers, then restores requested enable state.

## Dependencies
The driver depends on I2C, regmap, RTC, BCD helpers, OF matching, device properties, and nvmem through RTC helpers. It uses regmap bulk access and bit updates for alarm enables, flags, pin function, and oscillator capacitance.

## Integration points
OF compatibles are `nxp,pcf85263` and `nxp,pcf85363`. The RTC core receives standard time/alarm ops. The NVMEM framework sees one RAMBYTE region on PCF85263 and both RAMBYTE plus 64-byte RAM on PCF85363. Wake integration is driven by IRQ presence or `wakeup-source`.

## Risks
Alarm enable spans both alarm-enable bits and INTA interrupt-enable bits, so disabling must clear current flags to avoid stale events. The IRQ handler uses client data passed as the I2C client pointer and depends on correct setup in probe. The NVMEM registration result is not used to fail probe, so NVMEM errors may be less visible. Capacitance defaults to 7000 fF and warns on unknown values.

## Test/build signals
Build coverage needs I2C, OF, regmap, RTC, and NVMEM support. Runtime checks include time set/read, alarm IRQ delivery, wakeup-source behavior without IRQ, correct NVMEM count for each compatible, and successful capacitance property application for 6000, 7000, and 12500 fF.
