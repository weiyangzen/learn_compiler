# Research: sources/linux/arch/x86/math-emu/version.h

## Purpose
Carries the version-identification string for the `wm-FPU-emu` codebase.

## Important APIs/Data Structures
- Defines `FPU_VERSION` as `"wm-FPU-emu version 2.01"`.

## Control Flow
- No runtime control flow; this is a pure preprocessor definition.

## Dependencies
- None beyond whatever source includes the macro for banners, diagnostics, or metadata.

## Integration Points
- Provides a single textual version marker for the emulator subsystem.
- Useful for debug output or compatibility reporting if referenced elsewhere in `math-emu`.

## Risks
- The main risk is staleness: the string can stop matching the effective code lineage if nobody updates it.

## Test/Build Signals
- Build-time only; there are no tests attached to the macro.
- Consumers would fail only if the header disappeared or the macro name changed.
