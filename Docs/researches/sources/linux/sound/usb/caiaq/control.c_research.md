# Research: sources/linux/sound/usb/caiaq/control.c

## Purpose
Creates ALSA HWDEP controls for Native Instruments device LEDs, input modes, locks, and backlights, with product-specific control maps.

## Important APIs/data structures
Exports `snd_usb_caiaq_control_init`. Uses `control_state[256]`, `CNT_INTVAL`, `MASCHINE_BANK_SIZE`, `kcontrol_template`, and many `struct caiaq_controller` arrays keyed by USB product ID.

## Control flow
`control_info/get/put` interpret each control's `private_value` as either a bit in `control_state` or an integer index. Put callbacks update cached state, choose the right device command (`WRITE_IO` or `DIMM_LEDS`), and send either the whole state, a banked Maschine block, or a Traktor S4 EP8 two-byte update. Init selects the appropriate controller table by product and adds all controls.

## Dependencies
Depends on ALSA control/core/PCM headers, Linux USB/device APIs, and CAIAQ command helpers from `device.h`.

## Integration points
`device.c` calls control init after card registration and initial `control_state` setup. EP1 command helpers send state to hardware.

## Risks
Large product-specific index tables must match firmware layouts. On send failure, code rolls back cached state for the changed byte/index. Integer max ranges vary by device and must match hardware LED/backlight resolution.

## Test/build signals
Signals include visible ALSA HWDEP controls per product, successful LED/input-mode changes, correct Audio 4/8 DJ input mode ranges, and no EP1/EP8 command failures.
