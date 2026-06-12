# Research: sources/linux/drivers/media/pci/cobalt/cobalt-flash.h

## Purpose
Declares the Cobalt NOR flash probe and remove API.

## Important APIs/Data Structures
Exports `int cobalt_flash_probe(struct cobalt *cobalt);` and `void cobalt_flash_remove(struct cobalt *cobalt);`.

## Control Flow
No runtime flow exists in this header. Probe/remove sequencing is handled by `cobalt-driver.c`.

## Dependencies
Includes `cobalt-driver.h` for `struct cobalt` and hardware constants.

## Integration Points
Connects the core PCI driver to `cobalt-flash.c`, allowing flash MTD registration late in probe and removal early in teardown.

## Risks
The small interface hides the fact that the implementation uses a static map object; multi-card callers would need implementation changes, not just header changes.

## Test/Build Signals
Successful link of `cobalt-driver.o` with `cobalt-flash.o` validates the declarations. Runtime probe/remove messages and MTD registration validate behavior.
