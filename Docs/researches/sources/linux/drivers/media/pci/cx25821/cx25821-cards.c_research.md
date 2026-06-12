# Research: sources/linux/drivers/media/pci/cx25821/cx25821-cards.c

## Purpose
Defines the board table for cx25821 PCIe bridge devices.

## Important APIs/data structures
- `struct cx25821_board cx25821_boards[]` provides board metadata.
- `UNKNOWN_BOARD` is named `"UNKNOWN/GENERIC"` and explicitly sets `clk_freq = 0`.
- `CX25821_BOARD` is named `"CX25821"` and assigns `portb = CX25821_RAW` and `portc = CX25821_264`.

## Control flow
No executable control flow is present. The array is static configuration data consumed by setup and query paths.

## Dependencies
Depends on `cx25821.h` for board enum indexes, `struct cx25821_board`, and port-mode constants.

## Integration points
`cx25821-core.c` prints the board name during device setup and assigns `dev->board`. `cx25821-video.c` reports the board name through `VIDIOC_QUERYCAP`.

## Risks
The table only describes a generic unknown board and one CX25821 board. If hardware variants require different clocks, ports, or capabilities, this table may not be expressive enough. The actual setup path in the listed core source hard-codes `dev->board = 1`, limiting autodetection.

## Test/build signals
Build requires the enum indexes to match the array designators. Runtime signals are correct board name reporting and expected port behavior during device initialization.
