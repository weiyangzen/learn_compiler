# Research: sources/linux/include/linux/dtlk.h

## Purpose
This header defines constants and status structures for the DoubleTalk speech synthesizer driver.

## Important APIs/data structures
- Device constants define minor number, I/O extent, status/interrogate command values, clear command, and retry scaling.
- `TTS_*` bit masks describe text-to-speech status such as readable, speaking, writable, almost full, and almost empty.
- `LPC_*` constants and masks describe LPC synthesizer modes and buffer/speaking status.
- `struct dtlk_settings` stores DoubleTalk runtime settings returned by interrogation.

## Control flow
Driver code reads/writes device I/O ports using the command and status constants, polls status bits to decide when data can be read or written, clears speech using `DTLK_CLEAR`, and interprets settings data in `struct dtlk_settings`.

## Dependencies
The header uses `loops_per_jiffy` and `HZ` in the retry macro, so it is tied to kernel timing definitions in including contexts.

## Integration points
It integrates the DoubleTalk character/speech driver with low-level hardware command/status encoding.

## Risks
Status bit meanings are hardware-specific and polling timing depends on `DTLK_MAX_RETRIES`. Incorrect timing or bit interpretation can hang speech output, drop bytes, or spin too long.

## Test/build signals
Build coverage comes from the DoubleTalk driver. Runtime signals include successful interrogation/status reads, correct writable/readable polling, and reliable speech clear/output behavior.
