# Research: sources/linux/arch/m68k/include/asm/hp300hw.h

## Purpose
Declares the minimal HP300 hardware model interface used by the m68k port.

## Important APIs/Data Structures
- Exposes `hp300_model` as an `unsigned long` and includes `asm/bootinfo-hp300.h` for model-related boot definitions.

## Control Flow
- No executable flow exists in the header; consumers read `hp300_model` after platform setup populates it.

## Dependencies
- Depends on HP300 boot-information definitions from `asm/bootinfo-hp300.h`.

## Integration Points
- Used by HP300-specific initialization and machine-description code that branches on detected model.

## Risks
- The interface is intentionally thin, so incorrect initialization elsewhere would propagate as wrong model-specific behavior without local safeguards.

## Test/Build Signals
- Build signal is successful inclusion anywhere HP300 platform code references the model.
- Runtime validation is correct machine identification during early boot on HP300 hardware or emulation.
