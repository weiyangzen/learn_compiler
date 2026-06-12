# Research: sources/linux/drivers/input/touchscreen/sis_i2c.c

## Purpose
`sis_i2c.c` supports SiS 9200-family I2C touch panels. It reads variable-format I2C packets, validates packet length and optional CRC, handles multi-packet contact reports, and reports up to ten multitouch contacts.

## Important APIs/Data Structures
`struct sis_ts_data` stores the I2C client, input device, optional attention and reset GPIOs, and a 64-byte packet buffer. Packet parsing constants describe report IDs, optional area/pressure/scantime flags, contact layout, and supported max axes. `sis_read_packet()` parses the report, computes `crc_itu_t()` for touch packets, determines contact count and contact size, and rejects malformed packets. `sis_ts_report_contact()` maps firmware contact IDs to input slots with `input_mt_get_slot_by_key()`.

## Control Flow
Probe allocates state, obtains optional `attn` and `reset` GPIOs, toggles reset if available, allocates input, configures MT position/pressure/major/minor axes, initializes ten direct MT slots, requests a threaded IRQ, and registers input. The IRQ handler repeatedly calls `sis_ts_handle_packet()` while the optional attention GPIO remains asserted. Packet handling reads the first packet, tracks total contacts, reports up to five contacts per non-all-in-one packet, and loops for tail packets until all expected contacts are consumed. It then syncs the MT frame.

## Dependencies
The driver depends on I2C master receive, CRC-ITU-T helper, GPIO descriptors, threaded IRQs, OF optional matching, and the input MT core. The hardware packet format is the main external dependency.

## Integration Points
It registers as I2C driver `sis_i2c_ts` with I2C IDs `sis_i2c_ts` and `9200-ts`, plus OF compatible `sis,9200-ts`. Input consumers receive ABS_MT_POSITION_X/Y, ABS_MT_PRESSURE, ABS_MT_TOUCH_MAJOR, and ABS_MT_TOUCH_MINOR. Optional GPIOs integrate with board reset and attention line wiring.

## Risks
Invalid CRC, malformed length, unsupported report IDs, unexpected touch statuses, or nonzero counts in tail packets drop portions of reports. The IRQ loop depends on `attn_gpio` polarity matching hardware. The packet buffer is fixed at 64 bytes, so larger future firmware packets are rejected. Contact dimensions are scaled by a fixed area unit derived from a guessed diagonal.

## Test/Build Signals
Build with SiS I2C touchscreen, CRC-ITU-T, GPIO, and OF where needed. Runtime tests should verify reset sequencing, IRQ plus attention-loop behavior, CRC error logging with injected bad packets, more-than-five-contact multi-packet handling, slot reuse by contact ID, and clean release reporting for `SIS_STATUS_UP`.
