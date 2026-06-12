# Research: sources/linux/drivers/misc/ibmasm/remote.h

## Purpose
Defines IBM ASM remote input and remote-video register offsets, MMIO access macros, remote input packet layouts, queue helpers, button bits, and service-processor keysyms.

## Important APIs/Data Structures
Structures are `struct mouse_input`, `struct keyboard_input`, and `struct remote_input`. Macros compute MMIO addresses for mouse data, display width/height/depth, desktop info, VNC status, interrupt control/status, queue reader/writer, and queue entries. Constants define input types, mouse buttons, queue size, translation table size, and many X11-style keysyms.

## Control Flow
The inline `advance_queue_reader()` wraps the reader index at `REMOTE_QUEUE_SIZE`, writes it to hardware, and returns the new reader. Other macros perform direct `readl()`/`writel()` operations.

## Dependencies
Includes `<asm/io.h>` and expects `struct service_processor` to provide `base_address` in consuming C files.

## Integration Points
Used by `remote.c` for input event handling, `lowlevel.c` for detecting and clearing remote input interrupts, `ibmasmfs.c` for remote video setting files, and `uart.c` indirectly through shared low-level setup.

## Risks
The macros evaluate service-processor expressions directly and expose raw MMIO pointers. Queue and packet layouts must match firmware. The header uses `//` comments on keysyms, which is accepted by modern kernel C mode but is stylistically notable in older code.

## Test/Build Signals
Runtime validation comes from correct input queue consumption, working interrupt enable/clear, readable/writable remote video dimensions through ibmasmfs, and correct key/button mapping in input events.
