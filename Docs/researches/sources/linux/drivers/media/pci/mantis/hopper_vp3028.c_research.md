# Research: sources/linux/drivers/media/pci/mantis/hopper_vp3028.c

## Purpose
Provides card-specific hardware configuration and frontend initialization for the Hopper VP-3028 DVB-T card.

## Important APIs/Data Structures
Defines `hopper_vp3028_config` for the ZL10353 demodulator, `vp3028_frontend_init`, and exported `struct mantis_hwconfig vp3028_config`. Hardware metadata includes model name `VP-3028`, device type `DVB-T`, TS packet size, UART settings, power GPIO, and reset GPIO.

## Control Flow
Frontend init toggles reset low, powers the frontend on, waits, releases reset, powers on again, waits for stabilization, then probes `zl10353_attach` on the Mantis I2C adapter. It returns failure if power-on or frontend attachment fails.

## Dependencies
Depends on Mantis common/IOC/DVB helpers, ZL10353 frontend driver, I2C adapter state, GPIO reset/power helpers, and DVB frontend attachment.

## Integration Points
`hopper_cards.c` references `vp3028_config` through PCI driver data to configure probe. The common DVB initialization path calls `frontend_init`.

## Risks
Power/reset sequencing and delays are hardware-sensitive. The local `fe` parameter is assigned but not returned by pointer, so correctness relies on common attach conventions outside this file. Failure codes mix `-1` and errno values.

## Test/Build Signals
Build requires ZL10353 header availability. Runtime signals include successful frontend power-on, attach log for ZL10353, DVB adapter/frontend registration, and tuning a DVB-T transport.
