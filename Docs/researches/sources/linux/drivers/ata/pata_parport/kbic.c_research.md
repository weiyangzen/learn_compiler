# Research: sources/linux/drivers/ata/pata_parport/kbic.c
## Purpose
This file supports two closely related KingByte adapter families, the KBIC-951A and KBIC-971A. The common transfer logic is shared, while the two chips get separate connect/disconnect sequences and separate protocol registrations.

## Important APIs/Data Structures
The shared mechanics live in `kbic_read_regr()`, `kbic_write_regr()`, `kbic_read_block()`, and `kbic_write_block()`. Two protocol descriptors, `k951` and `k971`, point to those shared data-path routines but use different connect/disconnect and log callbacks, and `kbic_init()` registers both protocols in one module.

## Control Flow
Module initialization first registers the 951A backend and then the 971A backend, unwinding the first if the second fails. At runtime, the `pata_parport` core selects one protocol name or the other, and that choice determines whether the simpler 951A wakeup path or the `CCP()`-based 971A wakeup path runs before normal taskfile and block I/O begins.

## Dependencies
The file depends on `pata_parport.h`, raw I/O macros, and the exported `pata_parport_register_driver()` helpers because it uses explicit module init and exit rather than the single-protocol convenience macro. It also relies on the core to keep the selected protocol instance isolated even though both backends share the same low-level data path functions.

## Integration Points
This object contributes two distinct protocol names, `k951` and `k971`, to the core's protocol registry. That matters for both automatic probing and the manual `new_device` sysfs interface because users can request one chip family explicitly.

## Risks
The comments note that the 971A wakeup code interferes with 951A operation, which is why the file splits registration rather than trying to infer the variant dynamically. The block-transfer code also assumes sizes that are multiples of four for known applications, so unexpected transfer sizes would be riskier here than in the simpler byte-oriented backends.

## Test/Build Signals
The two separate adapter log strings are the main runtime signal because they show which protocol family was attached. Build validation is also easy to spot because both protocols should register on module load and both should unregister cleanly on module exit.
