# Research: sources/linux/arch/mips/include/uapi/asm/termbits.h

## Purpose
Defines the core MIPS termios flag bits and structure layouts used by tty ioctls, including extended `termios2`/`ktermios` speed fields and the exact control-character ordering.

## Important APIs/Data Structures
Key structures are `struct termios`, `struct termios2`, and `struct ktermios`; key constants include `NCCS`, `V*` indices, `I*`, `O*`, `C*`, `L*` flag bits, baud-rate constants, and `TCSANOW`/`TCSADRAIN`/`TCSAFLUSH` aliases.

## Control Flow
The header imports common generic tty bit definitions, then overlays the MIPS-specific struct shapes and bit assignments that tty drivers and libc must use consistently.

## Dependencies
Depends on `asm-generic/termbits-common.h` for shared base types and command IDs, and couples to tty drivers, line disciplines, and libc termios wrappers.

## Integration Points
Used by the tty ioctl layer, serial drivers, pseudo-terminal implementations, and userspace programs that configure terminal modes or custom baud rates.

## Risks
This is user ABI surface. Field order, bit masks, and baud encodings must stay stable or terminal configuration tools will silently program the wrong modes.

## Test/Build Signals
Build signal comes from broad inclusion by tty headers and drivers. Runtime coverage comes from termios/ioctl tests, serial console bring-up, and userland tools such as shells and terminal emulators.
