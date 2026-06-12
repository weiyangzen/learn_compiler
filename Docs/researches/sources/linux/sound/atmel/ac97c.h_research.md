# Research: sources/linux/sound/atmel/ac97c.h

## Purpose
`ac97c.h` defines register offsets, PDC aliases, status bits, mode bits, and AC97 slot-to-channel helper macros for the Atmel AC97 Controller driver.

## Important APIs/Data Structures
- Register offsets include mode, input/output channel assignment, channel A codec/data registers, codec channel registers, status, interrupt enable/disable/mask, and version.
- PDC aliases map AC97C transmit/receive pointer/count registers onto generic PDC register names.
- `AC97C_MR_*` bits enable the controller, force warm reset, and enable variable rate audio.
- `AC97C_CSR_*` bits describe TX/RX readiness, underrun/overrun, and end-of-transfer conditions.
- `AC97C_CMR_*` bits set sample size, endian mode, channel enable, and DMA enable.
- `AC97C_SR_*` bits describe channel A event, codec channel event, wakeup, and start-of-frame status.
- `AC97C_CH_MASK()` and `AC97C_CH_ASSIGN()` encode AC97 slot routing to controller channels.

## Control Flow
The header has no standalone execution. `ac97c.c` uses these macros while resetting the controller, assigning PCM slots, configuring channel A mode, enabling interrupts, testing codec read/write readiness, and driving PDC transfers.

## Dependencies
- AC97 slot constants such as `AC97_SLOT_PCM_LEFT` from ALSA AC97 headers.
- Atmel PDC constants from platform headers included by the implementation.
- The register definitions are specific to Atmel AC97C hardware.

## Integration Points
- Channel assignment macros are used by playback and capture prepare paths to route left/right slots to channel A.
- PDC aliases connect ALSA buffer management in `ac97c.c` to hardware next-pointer programming.
- Status and interrupt macros drive `atmel_ac97c_interrupt()`.

## Risks
- Slot assignment shifts assume AC97 slots start at slot 3 and fit the controller's 3-bit fields.
- Endian control bits must match ALSA format selection; incorrect settings produce byte-swapped audio.
- The header does not type MMIO accesses, so the implementation must use the correct raw read/write helpers.

## Test/Build Signals
- Compile coverage comes from `ac97c.c`.
- Runtime validation includes correct channel assignment for mono/stereo, VRA mode transitions, and ENDTX/ENDRX interrupt handling.
- Register definitions can be checked against successful AC97 codec read/write and PDC transfer operation.
