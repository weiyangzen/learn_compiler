# Research: sources/linux/scripts/gdb/linux/config.py

## Purpose
`config.py` registers `lx-configdump`, a GDB command that writes the embedded kernel configuration to a local file, equivalent to dumping `/proc/config.gz` on a running target.

## Important APIs/data structures
- `LxConfigDump` is the registered command.
- It reads `kernel_config_data` and `kernel_config_data_end`.
- It decompresses with `zlib.decompress(..., 16)` for gzip-wrapped data.

## Control flow
The command chooses `config.txt` or the provided filename, locates start/end symbols, reads compressed bytes from the inferior, decompresses them, writes the output file, and reports the destination.

## Dependencies
It depends on GDB Python, `zlib`, and `linux.utils.read_memoryview`. The target kernel must expose IKCONFIG data.

## Integration points
It provides debugger-side access to the built kernel config, useful when the target filesystem is unavailable.

## Risks
Missing symbols produce a GDB error suggesting `CONFIG_IKCONFIG`. The output path is local to the GDB host, not the target. Corrupt compressed data raises decompression errors.

## Test/build signals
Signals include successful command registration, output matching `/proc/config.gz` contents after decompression, and a clear error when IKCONFIG is absent.
