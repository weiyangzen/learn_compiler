# Research: sources/linux/drivers/ata/pata_parport/Makefile
## Purpose
This Makefile maps the `PATA_PARPORT` Kconfig symbols to the actual object files in the parallel-port ATA subsystem. It is the build glue that turns protocol selections into loadable modules or built-in objects.

## Important APIs/Data Structures
The relevant data here are the `obj-$(CONFIG_...) += ...` assignments. `pata_parport.o` is the core bus/libata bridge, and every protocol backend such as `aten.o`, `bpck.o`, `epat.o`, or `on26.o` is gated by its own configuration symbol.

## Control Flow
Kbuild evaluates each `CONFIG_PATA_PARPORT_*` symbol and includes the corresponding object when the symbol is enabled. There is no runtime logic in this file, but its decisions determine which protocol modules can later call `pata_parport_register_driver()` and participate in automatic or manual probing.

## Dependencies
The file depends on Kbuild conventions and on the symbol names exported by the local Kconfig file. It also depends on the source tree containing object files with exactly the listed basenames.

## Integration Points
This Makefile is the direct bridge between `drivers/ata/pata_parport/Kconfig` and the backend `.c` files. A missing or incorrect line here would not change source behavior, but it would silently prevent a protocol implementation from ever reaching runtime.

## Risks
The main risk is configuration skew: a backend can exist in source form but become unreachable if its object mapping is wrong or missing. Because the core and each protocol are independent objects, link-order or naming mistakes can also show up as missing modules rather than obvious compile failures.

## Test/Build Signals
Successful builds are the main signal: the expected module or built-in object should appear whenever the matching `CONFIG_` symbol is enabled. This file also makes it easy to audit whether every Kconfig symbol has a corresponding object mapping.
