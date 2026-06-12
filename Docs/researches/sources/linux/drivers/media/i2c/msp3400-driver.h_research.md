# Research: sources/linux/drivers/media/i2c/msp3400-driver.h

## Purpose
`msp3400-driver.h` is the private interface shared by the MSP3400 main driver and kthread implementation. It centralizes operation-mode constants, MSP carrier conversion, SCART routing constants, module parameter declarations, pad identifiers, the shared `msp_state` structure, state conversion helpers, and function prototypes crossing between `msp3400-driver.c` and `msp3400-kthreads.c`.

## Important APIs/Data Structures
- `MSP_CARRIER(freq)` converts constant MHz carrier values into the MSP fixed-point carrier representation used by demodulator carrier registers.
- Mode constants `MSP_MODE_*` describe AM detect, FM radio, terrestrial/satellite FM, NICAM variants, BTSC, and external-input operation.
- `OPMODE_*` constants select manual, autodetect, and autoselect behavior.
- `enum msp3400_pads` defines optional media-controller audio sink/source pads.
- `struct msp_state` stores the V4L2 subdev/control handler, revision and capability flags, radio/opmode/mode/standard state, NICAM and SCART state, route words, audio mode/subchannels, volume/mute controls, scan status, kthread/waitqueue flags, and optional media pads.
- `to_state()` and `ctrl_to_state()` are container helpers for subdev/control callbacks.

## Control Flow
The header has no executable control flow, but it defines the state contract that drives both source files. The main driver initializes most `msp_state` fields during probe, creates controls, and starts a thread. The kthread file mutates mode, standard, carrier, stereo/NICAM, and scan flags, then calls back into main-driver helpers for register I/O and volume handling.

Function prototypes divide responsibilities: `msp3400-driver.c` provides reset, demodulator/DSP reads and writes, SCART routing, volume update, and thread sleep; `msp3400-kthreads.c` provides standard naming, audio mode/stereo detection, three thread functions, and low-level carrier/mode programming.

## Dependencies
- `media/drv-intf/msp3400.h` for public MSP route constants.
- V4L2 device/control/media-controller headers for subdev, controls, and optional media pads.
- Linux I2C types are used in prototypes but included indirectly by the C files before use.

## Integration Points
- Included by both MSP implementation files, making it the private ABI between probe/control handling and asynchronous audio detection.
- Exposes module parameter variables declared in `msp3400-driver.c` and read in `msp3400-kthreads.c`.
- Bridges media-controller pad definitions to the main driver's optional entity setup.

## Risks
- `MSP_CARRIER()` uses floating-point syntax in a macro intended only for compile-time constants; callers must not pass runtime values.
- `struct msp_state` is shared mutable state for subdev callbacks and kthreads, with no locking annotations in the type itself.
- Public prototypes do not encode expected error conventions; several register helpers use `-1` rather than standard errno.
- Capability flags are compact `u8` fields without enum typing, so incorrect assignments are easy to miss at compile time.

## Test/Build Signals
- Build validates that both MSP C files agree on the shared function signatures and `struct msp_state` layout.
- Media-controller builds exercise the conditional `pads` member through `CONFIG_MEDIA_CONTROLLER`.
- Any change to mode constants, route constants, or shared fields requires compile and runtime testing across manual, autodetect, and autoselect paths.
