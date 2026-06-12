# Research: sources/linux/arch/sparc/prom/bootstr_64.c

## Purpose
Acquires and preserves the SPARC64 boot argument string, while keeping a bootloader-visible buffer layout that firmware and SILO expect.

## Important APIs/Data Structures
- Entry point: `prom_getbootargs()`.
- Important state: `bootstr_info` with `bootstr_len`, `bootstr_valid`, and `bootstr_buf` laid out contiguously.

## Control Flow
- If `CONFIG_CMDLINE` populated `bootstr_buf`, the function returns it immediately.
- Otherwise it reads `bootargs` from the PROM chosen node, marks the buffer valid, and serves the cached string on future calls.

## Dependencies
- Depends on `prom_chosen_node`, `prom_getstring()`, and bootloader assumptions about the `.data` layout.

## Integration Points
- Feeds the early SPARC64 command line while preserving compatibility with external bootloaders that know this structure's placement.

## Risks
- The layout comment is important: moving or refactoring the structure can break the bootloader contract without any compiler warning.

## Test/Build Signals
- Runtime signal is correct command-line propagation from PROM or `CONFIG_CMDLINE` into the early kernel boot path.
