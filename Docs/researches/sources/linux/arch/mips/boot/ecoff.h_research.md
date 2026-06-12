# Research: sources/linux/arch/mips/boot/ecoff.h

## Purpose
Provides low-level MIPS platform support centered on `ecoff.h` within this scoped source subset.

## Important APIs/Data Structures
- Data structures/types: `struct filehdr`, `struct scnhdr`, `struct aouthdr`
- Notable macros/constants: `FILHSZ`, `MIPSEBMAGIC`, `MIPSELMAGIC`, `SCNHSZ`, `SCNROUND`, `AOUTHSZ`, `OMAGIC`, `NMAGIC`, `ZMAGIC`, `SMAGIC`

## Control Flow
The file is largely declarative or inclusion-based, so its behavior comes from how other sources include or build it.

## Dependencies
- Headers: `<stdint.h>`

## Integration Points
Integration is local to the scoped MIPS platform support tree.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
