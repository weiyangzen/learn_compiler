# Research: sources/linux/kernel/elfcorehdr.c

## Purpose
`elfcorehdr.c` stores and parses the crash-kernel ELF core header location. The captured header address is used for vmcore handling and for identifying a kdump kernel boot.

## Important APIs/Data Structures
- `elfcorehdr_addr` is an exported `unsigned long long` initialized to `ELFCORE_ADDR_MAX`.
- `elfcorehdr_size` stores the optional ELF core header size.
- `setup_elfcorehdr()` parses the `elfcorehdr=` boot parameter.
- `early_param("elfcorehdr", setup_elfcorehdr)` registers early boot parsing.

## Control Flow
Early boot passes the `elfcorehdr=` argument to `setup_elfcorehdr()`. The parser reads an initial numeric value with `memparse()`. If the next character is `@`, the initial value is treated as size and the value after `@` becomes the physical address. The parser returns success if parsing advanced, otherwise `-EINVAL`.

## Dependencies
- Crash dump definitions from `linux/crash_dump.h`.
- Early-parameter infrastructure from `linux/init.h`.
- `memparse()` from kernel utility code.
- GPL symbol export infrastructure for `elfcorehdr_addr`.

## Integration Points
- Kexec passes this boot parameter to the capture kernel.
- vmcore and crash dump code consume `elfcorehdr_addr` and `elfcorehdr_size`.
- `is_kdump_kernel()` relies on the address state, which is why this code is under crash-dump configuration rather than only proc-vmcore logic.

## Risks
- Incorrect boot parameter parsing can make vmcore unavailable or misidentify a crash-kernel boot.
- A parameter without `@` supplies only an address and leaves size at its default zero value.
- The parser validates syntax minimally; later crash dump consumers must validate that the referenced physical memory is meaningful.

## Test/Build Signals
- Build depends on crash dump support in the surrounding kernel configuration.
- Boot tests should cover `elfcorehdr=addr`, `elfcorehdr=size@addr`, missing arguments, and malformed strings.
- Runtime signals are visible through consumers that check kdump state or expose `/proc/vmcore`.
