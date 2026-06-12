# Research: sources/linux/arch/parisc/include/asm/kbdleds.h

## Purpose
Declares keyboard LED control hooks for PARISC hardware with firmware- or platform-specific LED support.

## Important APIs/Data Structures
Defined inline/local routines: `kbd_defleds`.

## Control Flow
Thin declaration layer; runtime behavior lives in the platform LED/keyboard drivers.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_KEYBOARD_HIL`, `CONFIG_KEYBOARD_HIL_OLD`.

## Integration Points
Used by keyboard input code and PARISC LED support.

## Risks
Interface drift is low-level but user-visible: LED state updates can stop working if callers and providers diverge.

## Test/Build Signals
Signals are successful input-driver builds and observable keyboard LED toggling on supported systems.
