# Research: sources/linux/drivers/of/module.c

## Purpose
`module.c` builds OF modalias strings and requests matching kernel modules for Device Tree nodes.

## Important APIs/Data Structures
- `of_modalias()` formats a modalias from node name, device type, and compatible strings.
- `of_request_module()` allocates the alias string and calls `request_module()`.

## Control Flow
`of_modalias()` validates the destination buffer and length, then writes a base string containing node name and type. It iterates the `compatible` property and appends each entry prefixed by `C`, replacing spaces with underscores in successfully written portions. It returns the total size that would be needed, following `snprintf()` sizing semantics. `of_request_module()` first queries the required size with a NULL/zero buffer, allocates one extra byte for the terminator, formats the alias, forces the final byte to NUL, requests the module, and frees the buffer.

## Dependencies
The file depends on OF property iteration and node formatting, module autoload support, slab allocation, and string helpers.

## Integration Points
`device.c` uses `of_modalias()` for sysfs modalias and uevent modalias generation. Driver-core or subsystem code can call `of_request_module()` to trigger autoload for a node-compatible driver.

## Risks
The buffer validation exists because `vsnprintf()` cannot safely accept a NULL buffer with positive length. Callers must account for truncation by comparing returned size against buffer length. Compatible strings containing spaces are normalized only in the written buffer region. Modalias construction assumes `%pOFn` and OF device type formatting remain stable ABI inputs for module matching.

## Test/Build Signals
Build coverage comes from OF module autoload users and `device.c`. Runtime signals are module request attempts and correct `MODALIAS=of:...` uevents. There is no direct KUnit suite in this file.
