# Research: sources/linux/drivers/media/pci/mantis/mantis_vp1041.c

## Purpose
This file provides VP-1041/SkyStar/Cinergy DVB-S2 board support for the shared Mantis PCI bridge driver. It translates one physical board design into the generic `mantis_hwconfig` contract used by probe and DVB setup.

## Important APIs/Data Structures
Important elements include stb0899/stb6100/lnbp21 configuration blocks, voltage control integration, and `vp1041_config`. The exported `struct mantis_hwconfig` supplies model name, device type, TS packet size, UART settings, GPIO power/reset lines, I2C mode, and `frontend_init` callback.

## Control Flow
During PCI probe, the ID table selects this config. `mantis_dvb_init` later calls the file's frontend init callback, which normally powers the frontend, performs a soft reset, attaches demodulator and tuner drivers through `mantis->adapter`, stores the resulting `mantis->fe`, and returns status to DVB registration. Board-specific helper callbacks may be installed in frontend ops.

## Dependencies
It depends on Mantis common/DVB/IOC helpers, Linux DVB frontend APIs, the relevant demodulator/tuner driver headers, and the Mantis I2C adapter initialized earlier in probe.

## Integration Points
Integration points are frontend power/reset, multi-chip satellite attach, tuner attach, LNB control, and DVB-S2 registration. The exported config is referenced by `mantis_cards.c` through the PCI ID table.

## Risks
Frontend attachment is sensitive to I2C addresses, reset timing, GPIO numbering, and optional tuner/LNB helper availability. A failure leaves the generic DVB setup to unwind partially initialized DVB objects.

## Test/Build Signals
Build requires the selected demod/tuner frontend drivers to be reachable. Runtime signals are successful frontend attach logs, adapter/frontend node creation, tuning/lock for the board's delivery system, and correct power-down on removal.
