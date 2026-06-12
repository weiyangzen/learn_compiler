# Research: sources/linux/include/sound/aci.h

## Purpose
This header describes the Miro ACI command interface used by legacy sound hardware. It provides register offsets, command codes, mixer get/set codes, the per-device ACI state structure, and command access prototypes.

## Important APIs/Data Structures
Register offsets include `ACI_REG_COMMAND`, `ACI_REG_STATUS`, `ACI_REG_BUSY`, and `ACI_REG_RDS`. Command constants cover mute, power amp, tuner mute/mono, IDE/WSS/solo/preamp settings, tuner read/write, version/ID reads, initialization, status, and errors. Mixer constants define right-channel get/set register values with documented channel offsets. `struct snd_miro_aci` stores the ALSA card, base I/O port, vendor/product/version, amp/preamp/solo state, and an `aci_mutex`. `snd_aci_cmd()` sends a three-byte command sequence, and `snd_aci_get_aci()` returns the active ACI object.

## Control Flow
Driver code initializes a `snd_miro_aci` instance with the I/O port and device metadata, serializes access through `aci_mutex`, and sends device commands via `snd_aci_cmd()`. Mixer and tuner operations select the correct command constants and interpret the returned status or value. Global retrieval through `snd_aci_get_aci()` lets related code reach the shared ACI controller.

## Dependencies
This header references `struct snd_card` and `struct mutex` but does not include their definitions directly, so includers must already have ALSA core and mutex types visible. Hardware access is by I/O port offsets and command values.

## Integration Points
The ACI object integrates with ALSA card setup, mixer control callbacks, tuner handling, and board-specific Miro driver code. The constants map directly to hardware command protocol fields rather than ALSA generic control IDs.

## Risks
The command protocol is timing-sensitive, with `ACI_MINTIME` documenting a timeout limit. Channel offsets differ between get and set paths, and `MASTER` has a special set offset, so mixer callbacks can easily address the wrong channel if they treat all controls uniformly. The singleton-style `snd_aci_get_aci()` can be awkward for multi-device assumptions.

## Test/Build Signals
Build signals include successful compilation of the Miro driver paths that include this header. Runtime signals are successful ACI initialization, version/ID reads, mixer channel changes affecting the expected side, tuner status reads, and absence of timeout or `ACI_ERROR_OP` responses during normal control operations.

