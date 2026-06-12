# Research: sources/linux/include/linux/nvram.h

## Purpose
`nvram.h` defines a generic wrapper around architecture-specific NVRAM operations. It exposes byte and buffered read/write helpers that delegate to `arch_nvram_ops`, while providing harmless unsupported behavior when an operation is absent.

## Important APIs/Data Structures
- `struct nvram_ops` contains optional callbacks for size, byte read/write, buffered read/write, sync, and misc character-device file operations.
- `arch_nvram_ops` is the architecture-provided implementation table.
- Inline helpers include `nvram_get_size()`, `nvram_read_byte()`, `nvram_write_byte()`, `nvram_read_bytes()`, `nvram_write_bytes()`, `nvram_read()`, and `nvram_write()`.

## Control Flow
Callers invoke generic helpers. Each helper tests whether the corresponding architecture callback exists, then delegates to it. Missing size returns zero, missing byte read returns `0xff`, missing byte write is a no-op, and missing buffered read/write returns `-ENXIO`.

## Dependencies
The header relies on kernel ssize/size/loff types and optional file-operation types through including contexts. Architecture code supplies `arch_nvram_ops`.

## Integration Points
Legacy architecture NVRAM drivers, firmware variable storage, and misc device implementations use this wrapper to expose consistent access. The `read`, `write`, `mmap`, `ioctl`, and `llseek` operation pointers can integrate directly with character-device file operations.

## Risks
Default fallback values can hide missing hardware support if callers do not check size or error returns. Byte and buffered operations may have different availability. NVRAM writes are persistent and architecture-specific, so bounds and permission checks belong in the implementation.

## Test/Build Signals
Tests should cover callbacks present and absent, byte read/write, buffered read/write with position updates, size reporting, sync behavior, and misc-device operations where implemented. Architecture builds without NVRAM support should still compile and return the documented fallback values.
