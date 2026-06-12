# Research: sources/linux/drivers/media/i2c/msp3400-kthreads.c

## Purpose
`msp3400-kthreads.c` implements asynchronous audio-standard detection, carrier programming, stereo/NICAM monitoring, and audio source selection for the MSP34xx TV sound processor family. It keeps slow carrier scans and hardware autodetection out of V4L2 ioctl paths by running one of three kernel-thread loops selected by the main driver.

## Important APIs/Data Structures
- `msp_stdlist[]` maps MSP autodetection return codes to carrier frequencies, names, and V4L2 standards.
- `msp3400c_init_data[]` holds FIR coefficients, carrier defaults, demodulator mode registers, DSP source, and matrix values for manual mode programming.
- Carrier-detection tables describe candidate main, 5.5 MHz secondary, and 6.5 MHz secondary carriers.
- Exported-to-main functions include `msp_standard_std_name()`, `msp_set_audmode()`, `msp_detect_stereo()`, `msp3400c_thread()`, `msp3410d_thread()`, `msp34xxg_thread()`, `msp3400c_set_mode()`, and `msp3400c_set_carrier()`.
- The file consumes `struct msp_state`, module parameters, and register helpers from `msp3400-driver.h`.

## Control Flow
Manual/pre-autodetect flow (`msp3400c_thread`) sleeps until woken, mutes audio, programs AM detect mode, scans candidate main carriers, scans possible secondary carriers based on the main result, chooses an FM/NICAM/AM mode, sets final carriers, unmutes, applies audio mode, and periodically monitors stereo/NICAM status.

Autodetect flow (`msp3410d_thread`) selects a forced standard for radio or NTSC, otherwise triggers demodulator autodetection, waits for a result, maps the returned code to `msp_stdlist`, configures mode-specific state and prescales, applies audio mode, unmutes, and monitors stereo/NICAM when needed.

G-family autoselect flow (`msp34xxg_thread`) resets/reinitializes the chip, chooses the G-mode `modus`, programs the requested or automatic standard, waits briefly for autodetection, records detected V4L2 standard, restores ACB/source routing, unmutes, and only periodically monitors stereo/SAP for BTSC.

Shared helpers program carrier registers, full demodulator modes, source matrices, G-family source routes, audio mode selection, and stereo detection. `watch_stereo()` invokes the appropriate detector and reapplies audio mode when subchannels change.

## Dependencies
- Linux kthread/freezer/suspend support and V4L2 standard/tuner subchannel constants.
- `msp3400-driver.c` for I2C register access, reset/sleep/volume helpers, SCART routing, and module parameter storage.
- `media/drv-intf/msp3400.h` route/source constants used by G-family source selection.

## Integration Points
- The main driver selects these thread entry points according to `state->opmode`.
- V4L2 tuner operations in the main driver call `msp_set_audmode()` and `msp_detect_stereo()` to synchronize user-requested audio modes and reported subchannels.
- Shared `state->restart`, `state->watch_stereo`, `state->scan_in_progress`, `state->std`, `state->mode`, and `state->rxsubchans` fields are the synchronization surface between ioctl/control paths and kthreads.

## Risks
- Long-running detection loops rely on `msp_sleep()` restart checks; missing a restart check could delay channel changes or removal.
- Carrier-detection heuristics and thresholds are hardware/standard specific and can choose mono or wrong standards on noisy inputs.
- `msp_amsound`, `msp_standard`, `msp_dolby`, `msp_once`, and stereo-threshold module parameters materially change detection and routing behavior.
- Shared state is updated without explicit locking; correctness depends on simple flag handoff and idempotent hardware reprogramming.
- Some I2C write failures are ignored in long programming sequences, so partial hardware configuration is possible.

## Test/Build Signals
- Build validates linkage against the main driver helpers and shared `msp_state` declarations.
- Runtime diagnostics are mainly `dev_dbg_lvl()` messages gated by `msp_debug`.
- Functional testing should cover all three operation modes, PAL/SECAM/NTSC/radio standards, NICAM, BTSC SAP/stereo, SCART external routing, restart during scans, freezer behavior, and `msp_once` one-shot monitoring.
