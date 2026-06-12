# Research: sources/linux/arch/powerpc/include/asm/backlight.h

## Purpose
Declares the PowerMac/PowerBook backlight control interface used by PowerPC platform code. It exposes the shared device pointer, lock, and control helpers without embedding policy.

## Important APIs/Data Structures
Important symbols are `pmac_backlight`, `pmac_backlight_mutex`, `pmac_has_backlight_type()`, `pmac_backlight_key()`, convenience wrappers `pmac_backlight_key_up/down()`, legacy brightness getters/setters, and `pmac_backlight_enable/disable()`.

## Control Flow
There is almost no local control flow beyond the inline up/down wrappers mapping to direction values 0 and 1. Real behavior lives in the platform implementation referenced in the header comment.

## Dependencies
Depends on the Linux backlight core types, mutex support, and `arch/powerpc/platforms/powermac/backlight.c` providing the implementations. It is kernel-only API surface.

## Integration Points
Used by PowerMac platform code, input handlers for brightness keys, and any PowerPC-specific backlight management logic that wants a common interface.

## Risks
The global device pointer plus external locking contract means callers must honor the implementation’s mutex rules. Legacy brightness APIs also imply compatibility baggage that may not map neatly to modern backlight expectations.

## Test/Build Signals
Build signal is successful linkage against the PowerMac backlight implementation. Runtime signals are brightness key handling and backlight state changes on supported hardware.
