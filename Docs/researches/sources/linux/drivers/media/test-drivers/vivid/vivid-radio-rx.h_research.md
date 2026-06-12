# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-rx.h

## Purpose
`vivid-radio-rx.h` declares the vivid radio receiver read/poll and ioctl helper functions.

## Important APIs/Data Structures
The header exports `vivid_radio_rx_read()`, `vivid_radio_rx_poll()`, `vivid_radio_rx_enum_freq_bands()`, `vivid_radio_rx_s_hw_freq_seek()`, `vivid_radio_rx_g_tuner()`, and `vivid_radio_rx_s_tuner()`. These operate on V4L2 file, poll, frequency-band, seek, and tuner structures.

## Control Flow
The vivid radio RX file-operations and ioctl tables can route userspace read, poll, enum-band, seek, and tuner calls through these prototypes.

## Dependencies
It assumes V4L2, file, poll, and userspace pointer types are available from includers.

## Integration Points
Included by `vivid-radio-rx.c`, control/kthread files, and likely core ioctl registration code outside this subset.

## Risks
Signature drift against the V4L2 ioctl table would cause compile errors or incorrect dispatch. The read prototype exposes raw RDS block I/O only when controls select that mode.

## Test/Build Signals
Build catches prototype/implementation mismatches. Runtime signals are radio RX device operations correctly reaching these helpers.
