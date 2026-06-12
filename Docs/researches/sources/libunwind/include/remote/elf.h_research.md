# Research: sources/libunwind/include/remote/elf.h

## Purpose
This header is a small portability wrapper for remote ELF parsing on Windows/remote builds. It collects the FreeBSD-derived ELF common, 32-bit, and 64-bit definitions under a single include path when system ELF headers are unavailable or unsuitable.

## Important APIs/Data Structures
- Includes `freebsd-elf_common.h`, `freebsd-elf32.h`, and `freebsd-elf64.h`.
- Defines include guard `ELF_H`.

## Control Flow
- No runtime control flow exists; the header simply selects the bundled ELF type universe for downstream code.

## Dependencies
- Depends on `<inttypes.h>` and the bundled FreeBSD-derived ELF headers in the same directory.

## Integration Points
- Used by the Windows remote CMake build and any code path that cannot rely on native `<elf.h>`.
- Supports remote readers and image parsers that need ELF structures independently of the host platform.

## Risks
- Bundled ELF definitions must stay compatible with the consumer code and with the target binaries being parsed.
- Because this is a shadow header, drift from mainstream system ELF headers can introduce subtle parsing bugs.

## Test/Build Signals
- Signals are indirect: successful remote-build compilation on Windows and correct ELF parsing in remote-unwind scenarios.
- Include-order or type-conflict issues would surface at compile time.
