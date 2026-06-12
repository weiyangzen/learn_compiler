# Research: sources/linux/drivers/media/pci/mantis/mantis_input.c

## Purpose
`mantis_input.c` registers and drives the remote-control input device associated with Mantis UART scancodes.

## Important APIs/Data Structures
The exported surface is `mantis_input_init`, `mantis_input_exit`, and `mantis_input_process`. It uses `struct rc_dev`, `mantis->device_name`, `mantis->input_phys`, and `mantis->rc_map_name`.

## Control Flow
Init allocates an RC device, fills identity strings, bus/vendor/product/version metadata, allowed protocols, driver name, and selected keymap, then registers it. UART receive work calls `mantis_input_process`, which reports a scancode through `rc_keydown`. Exit unregisters the RC device and clears the pointer.

## Dependencies
It depends on the Linux remote-control core, PCI identity data, and Mantis UART code as the scancode producer.

## Integration Points
`mantis_cards.c` initializes input before UART so UART work can emit scancodes. Board PCI entries provide RC map names for supported remotes.

## Risks
If UART delivers malformed scancodes or `config->bytes` is wrong, input events may be incorrect. Boards without an RC map need to tolerate `NULL` keymap behavior.

## Test/Build Signals
Build validates RC core symbols. Runtime signals include an rc/input device appearing, correct key events from the remote, and no events after input exit.
