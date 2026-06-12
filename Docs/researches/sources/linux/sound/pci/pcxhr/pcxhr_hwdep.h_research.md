# Research: sources/linux/sound/pci/pcxhr/pcxhr_hwdep.h

## Purpose

This header defines firmware stage indexes and exports the PCXHR firmware setup/reset interface implemented by `pcxhr_hwdep.c`.

## Important APIs/Data Structures

- Firmware index macros identify the load order: internal Xilinx, communication Xilinx, DSP EEPROM, DSP boot, and DSP main image.
- `PCXHR_FIRMWARE_FILES_MAX_INDEX` defines the stage count used by firmware tracking bit masks.
- Exported functions are `pcxhr_setup_firmware(struct pcxhr_mgr *mgr)` and `pcxhr_reset_board(struct pcxhr_mgr *mgr)`.

## Control Flow

The header itself has no runtime flow. Its index constants are consumed as bit positions in `mgr->dsp_loaded` and as stage selectors in the firmware loading state machine.

## Dependencies

It requires callers to have a visible `struct pcxhr_mgr` declaration, usually through `pcxhr.h`. It has no direct includes beyond its include guard.

## Integration Points

`pcxhr.c` calls setup during probe and reset during free. `pcxhr_core.c` includes this header for firmware-stage context, and `pcxhr_hwdep.c` implements the declared functions and uses the constants to update load state.

## Risks

Changing index values would break firmware ordering and the `dsp_loaded` bitmask protocol. Adding stages requires updating the firmware loader table, reset logic, and any code checking the main-DSP bit.

## Test/Build Signals

Successful PCXHR builds validate the prototypes. Runtime signals are correct firmware stage progression and reset behavior that matches the loaded-stage bits.
