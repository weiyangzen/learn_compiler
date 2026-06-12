# Research: sources/linux/lib/pldmfw/Makefile

## Purpose
This Makefile wires the PLDM firmware update library into the kernel build when `CONFIG_PLDMFW` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_PLDMFW) += pldmfw.o` is the only build rule.
- The object corresponds to `sources/linux/lib/pldmfw/pldmfw.c`.

## Control Flow
Kbuild evaluates the configuration symbol and includes or omits `pldmfw.o` from the directory's built objects.

## Dependencies
The rule depends on Kbuild configuration providing `CONFIG_PLDMFW` and on the local C source compiling with its public and private PLDM firmware headers.

## Integration Points
Drivers that select or depend on `PLDMFW` receive the exported `pldmfw_flash_image()` and `pldmfw_op_pci_match_record()` helpers.

## Risks
The Makefile contains no fallback object list; if `CONFIG_PLDMFW` is disabled, no PLDM firmware update library is built. Build failures in `pldmfw.c` are surfaced only when the config enables this object.

## Test/Build Signals
The main signal is that enabling `CONFIG_PLDMFW` produces `pldmfw.o` and exported PLDM firmware helper symbols; disabling it omits them.

