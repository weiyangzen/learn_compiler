# Research: sources/linux/drivers/media/radio/radio-cadet.c

## Purpose
This standalone ISA/PNP V4L2 driver supports the ADS Cadet AM/FM/RDS radio card. Unlike several other ISA drivers in this directory, it does not use `radio-isa`; it implements its own V4L2 device, frequency bands, tuner programming, mute control, RDS read buffer, and timer polling.

## Important APIs/data structures
`struct cadet` stores V4L2/video/control state, I/O port, band/frequency/tune/signal state, wait queue, RDS timer, circular RDS buffer indices/status, mutex, and reading flag. Key functions include `cadet_getstereo`, `cadet_gettune`, `cadet_getfreq`, `cadet_settune`, `cadet_setfreq`, RDS timer/read/poll helpers, V4L2 tuner/frequency/band/control callbacks, PNP probe, ISA probing, init, and exit.

## Control flow
Init optionally registers PNP probing, falls back to scanning eight known I/O ports, claims the selected region, registers V4L2 and mute control, tunes the FM default, initializes the video device with radio/read/RDS capabilities, and registers a node. Setting frequency chooses AM or FM based on the requested value, clamps to the relevant band, writes tuner FIFO commands, waits for lock across signal thresholds, and resets RDS. Reads or poll start the RDS timer, which periodically drains hardware FIFO into a circular buffer and wakes readers. Release stops the timer when the last file handle closes.

## Dependencies
The driver depends on ISA I/O ports, optional PNP, V4L2 device/ioctl/control/fh/event helpers, timers, wait queues, and user-copy helpers. It defines AM and FM `v4l2_frequency_band` entries.

## Integration points
Userspace sees a V4L2 radio node with tuner, frequency-band enumeration, read/poll for RDS capture, and mute control. PNP can provide the I/O port; otherwise module parameter or probing supplies it.

## Risks
The global single-device `cadet_card` means only one device is supported. ISA probing writes to candidate ports and is inherently risky. The RDS ring uses 8-bit indices and drops data on overflow-like conditions; timer polling must be stopped correctly on final close. Frequency selection between AM/FM uses a midpoint heuristic.

## Test/build signals
Build requires `CONFIG_RADIO_CADET`. Runtime signals include PNP or manual port discovery, successful V4L2 radio registration, AM/FM frequency setting, RDS reads waking via poll, and cleanup muting/releasing the I/O region.
