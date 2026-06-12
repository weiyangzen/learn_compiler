# Research: sources/linux/drivers/input/touchscreen/surface3_spi.c

## Purpose
`surface3_spi.c` drives the Ntrig/Microsoft Surface 3 touchscreen over SPI. It reads fixed-size SPI packets, dispatches touch and pen report types, registers separate input devices for capacitive touch and pen/stylus, and handles ACPI-based reset GPIO power sequencing.

## Important APIs/Data Structures
`struct surface3_ts_data` stores the SPI device, two reset GPIOs, touch input, pen input, current pen tool, and an aligned 264-byte read buffer. Packed `surface3_ts_data_finger` and `surface3_ts_data_pen` describe on-wire touch and pen records. The driver uses `spi_read()`, GPIO descriptor APIs, `input_mt_get_slot_by_key()`, input MT helpers, threaded IRQs, and ACPI matching.

## Control Flow
Probe configures SPI mode 0 and 8 bits per word, allocates state, gets two indexed GPIOs, toggles power off/on via reset lines, creates and registers the touch input, creates and registers the pen input, and requests a threaded IRQ. The IRQ handler reads one full packet and calls `surface3_spi_process()`. Processing checks a fixed header, switches on byte 9, and routes touch packets to a loop over up to 13 finger records or pen packets to a single pen report. Suspend disables IRQ and powers off; resume powers on and re-enables IRQ.

## Dependencies
The driver depends on SPI, ACPI ID `MSHW0037`, GPIO descriptors, threaded IRQs, and the input MT core. It uses unaligned little-endian helpers for packed packet fields.

## Integration Points
It registers as SPI driver `Surface3-spi`. Touch input reports ABS_MT_POSITION_X/Y and width axes with fixed Surface 3 geometry and resolution. Pen input reports ABS_X/Y, ABS_PRESSURE, BTN_TOUCH, BTN_STYLUS, BTN_TOOL_PEN, and BTN_TOOL_RUBBER. Power integration assumes two GPIO reset/power lines indexed from firmware description.

## Risks
The header mismatch path logs an error but still processes the packet, so corrupted packets with a known report type can leak into input reporting. Touch record termination depends on status bit `0x10`; malformed packets may stop early or scan all 13 records. Pen tool switching fakes proximity-out when switching between pen and rubber; consumers may see extra syncs. Fixed coordinate ranges and resolutions are Surface 3 specific.

## Test/Build Signals
Build with Surface3 SPI, ACPI, SPI, GPIO, and input MT support. Runtime tests should verify SPI setup, GPIO power sequencing, IRQ packet reads, simultaneous separate touch and pen devices, pen/rubber switching, suspend/resume IRQ and power behavior, and robustness against unknown packet types.
