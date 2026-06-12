# Research: sources/linux/drivers/scsi/pcmcia/aha152x_core.c

## Purpose
`aha152x_core.c` is a tiny wrapper that compiles the generic `aha152x.c` core in a PCMCIA-specific mode for the `aha152x_cs` module.

## Important APIs/Data Structures
- `AHA152X_PCMCIA` enables PCMCIA-specific sections in the included core.
- `AHA152X_STAT` enables status/statistics support in the included core.
- `#include "aha152x.c"` pulls the full core implementation into this object.

## Control Flow
There is no local control flow. Compilation defines feature macros, then includes the core C implementation so kbuild links it with `aha152x_stub.o` as `aha152x_cs.o`.

## Dependencies
This file depends completely on sibling/parent `aha152x.c` and the expected preprocessor hooks in that core file. It also depends on the PCMCIA Makefile multi-object composition.

## Integration Points
The PCMCIA stub calls core functions such as `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()`, which are made available through this wrapper object.

## Risks
- Including a `.c` file makes local macro order part of the ABI between wrapper and core.
- Any change in `aha152x.c` macro expectations can silently alter PCMCIA behavior.
- The wrapper itself offers no guards or tests for mismatched core configuration.

## Test/Build Signals
The main signal is successful linking of `aha152x_cs.o` with symbols expected by `aha152x_stub.c`. Runtime validation comes from the PCMCIA stub successfully probing, resetting, and releasing an AHA152X-compatible host.
