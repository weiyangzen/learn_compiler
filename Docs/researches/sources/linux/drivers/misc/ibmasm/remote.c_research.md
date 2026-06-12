# Research: sources/linux/drivers/misc/ibmasm/remote.c

## Purpose
Converts IBM ASM remote mouse and keyboard events from service-processor MMIO queues into Linux input events.

## Important APIs/Data Structures
Public functions are `ibmasm_handle_mouse_interrupt()`, `ibmasm_init_remote_input_dev()`, and `ibmasm_free_remote_input_dev()`. It uses translation tables `xlate_high[]` and `xlate[]`, `struct remote_input`, and Linux `struct input_dev` for mouse and keyboard devices.

## Control Flow
Initialization allocates mouse and keyboard input devices, fills PCI IDs and capabilities, registers the mouse then keyboard, and enables mouse interrupts. The interrupt handler reads queue reader/writer indexes, validates them against `REMOTE_QUEUE_SIZE`, copies each remote input entry from MMIO, emits debug text, reports absolute mouse coordinates/buttons or key events through input core, advances the hardware reader, and rechecks the writer. Free disables mouse interrupts and unregisters both input devices.

## Dependencies
Depends on input core, PCI device metadata, remote register macros from `remote.h`, service-processor state from `ibmasm.h`, and MMIO copy helpers.

## Integration Points
Called from `lowlevel.c` when a mouse interrupt is pending. Initialized and freed by `module.c` during PCI probe/remove. Remote display settings are exposed separately by ibmasmfs using `remote.h` register macros.

## Risks
Keyboard translation indexes trust the low byte of high keysyms and direct table indexing for low keysyms; unsupported codes map to zero/reserved. Queue corruption resets the reader to zero and stops processing. Mouse ranges are fixed at 1600x1200 rather than read from hardware max registers.

## Test/Build Signals
Runtime signals include registered input devices named IBM ASM remote mouse/keyboard, events arriving through `/dev/input`, queue reader advancement, and no stuck interrupts after processing.
