# Research: sources/linux/include/linux/kernel_read_file.h

## Purpose
`kernel_read_file.h` defines the typed kernel file-reading interface used for security-sensitive loads such as firmware, modules, kexec images, policies, and certificates.

## Important APIs and Data Structures
`enum kernel_read_file_id` is generated from `__kernel_read_file_id()` and classifies what is being read. `kernel_read_file_str[]` and `kernel_read_file_id_str()` map ids to strings. APIs include `kernel_read_file()`, `kernel_read_file_from_path()`, `kernel_read_file_from_path_initns()`, and `kernel_read_file_from_fd()`.

## Control Flow
Callers pass an open file, path, init namespace path, or fd plus offset, output buffer pointer, buffer limit, optional file size output, and purpose id. `kernel_read_file_id_str()` bounds-checks the id and falls back to `READING_UNKNOWN`.

## Dependencies
The header depends on `linux/file.h` and kernel types. Implementations integrate with file I/O, allocation, and security hooks outside this header.

## Integration Points
Module loading, firmware loading, kexec, security policy loading, and certificate parsing can use the purpose id for LSM, IMA, or audit decisions.

## Risks
The id describes what is being read, not the source or mechanism; passing `READING_UNKNOWN` or the wrong id can bypass intended policy distinctions. Buffer-size and file-size handling must be checked by callers.

## Test/Build Signals
Build signals come from module, firmware, kexec, and security loaders. Runtime signals include successful reads with correct ids, security hook enforcement, and rejection of oversized or invalid files.
