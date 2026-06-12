# Research: sources/linux/tools/lib/subcmd/help.h

## Purpose
Defines command-name storage structures and declares command-list loading.

## Important APIs/Data Structures
`struct cmdnames` tracks allocation count, item count, and an array of `struct cmdname *`. `struct cmdname` stores `len` and a flexible `name[]`. `mput_char()` prints a repeated character. `load_command_list()` is declared.

## Control Flow
Header only; callers allocate/initialize `struct cmdnames`, pass them to implementation functions, and later clean them via implementation helpers.

## Dependencies
Includes `sys/types.h` and `stdio.h`.

## Integration Points
Shared between help listing code and command frontends.

## Risks
`len` is also used as a similarity index in implementation comments, so callers should not assume it is immutable in all contexts. The header exposes raw allocation fields, so misuse can corrupt list ownership.

## Test/Build Signals
Compile consumers and validate ABI expectations for flexible array allocation.
