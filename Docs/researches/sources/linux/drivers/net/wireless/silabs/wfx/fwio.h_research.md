# Research: sources/linux/drivers/net/wireless/silabs/wfx/fwio.h

## Purpose
`fwio.h` declares the WFX firmware/hardware initialization entry point.

## Important APIs/Data Structures
It forward-declares `struct wfx_dev` and declares `int wfx_init_device(struct wfx_dev *wdev)`.

## Control Flow
The common probe path calls `wfx_init_device()` to prepare the chip and load firmware before normal HIF messages are expected.

## Dependencies
It depends on the implementation in `fwio.c` and the `wfx_dev` object assembled by transport probe code.

## Integration Points
The header connects `main.c` probe logic to firmware upload and low-level hardware setup.

## Risks
The function is a hard probe prerequisite; failures prevent device registration. Callers must not invoke normal firmware HIF APIs before it completes.

## Test/Build Signals
Signals include successful compilation of `main.o` and `fwio.o`, firmware boot during probe, and startup indication after initialization.
