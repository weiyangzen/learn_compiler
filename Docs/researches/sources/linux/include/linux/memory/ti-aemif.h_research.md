# Research: sources/linux/include/linux/memory/ti-aemif.h

## Purpose
Declares timing data and helper APIs for the Texas Instruments AEMIF asynchronous external memory interface driver. The header lets AEMIF users validate and program chip-select timing values expressed in clock cycles minus one.

## Important APIs/Data Structures
- `struct aemif_cs_timings` stores turn-around, read hold/strobe/setup, and write hold/strobe/setup timings.
- `struct aemif_device` is forward-declared as the controller instance handle.
- `aemif_set_cs_timings()` applies timing values to a selected chip select.
- `aemif_check_cs_timings()` validates a timing structure before programming.

## Control Flow
Board, memory, or child-device code prepares `struct aemif_cs_timings`, optionally validates it with `aemif_check_cs_timings()`, and calls `aemif_set_cs_timings()` for the target chip-select on an AEMIF controller.

## Dependencies
The header is intentionally small and relies on Linux integer types such as `u32` and `u8` through the including context. The implementation depends on the TI AEMIF controller driver.

## Integration Points
Integrates TI SoC board or child-device timing setup with the AEMIF memory controller driver and external asynchronous memory devices connected to individual chip selects.

## Risks
Bad timing values can make external memory unreliable or inaccessible. Values are encoded as cycles minus one, so callers must convert from datasheet timing correctly. Chip-select numbers must match the attached device wiring.

## Test/Build Signals
Build coverage comes from TI AEMIF driver and users of the timing helpers. Runtime validation should cover timing validation failures, programmed timing registers, chip-select access, and stability of attached asynchronous memory devices.
