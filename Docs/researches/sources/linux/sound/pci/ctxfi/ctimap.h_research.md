# Research: sources/linux/sound/pci/ctxfi/ctimap.h

## Purpose
This header defines the generic input mapper entry shape and the list-management API used by ctxfi input mapper users.

## Important APIs and Data Structures
`struct imapper` stores the source `slot`, consuming `user`, mapper RAM `addr`, linked `next` address, and Linux list node. The API consists of `input_mapper_add()`, `input_mapper_delete()`, and `free_input_mapper_list()`.

## Control Flow
There is no executable control flow in the header. It describes a callback-oriented API where add/delete operations update a list and call `map_op(data, entry)` for hardware programming.

## Dependencies
The header depends on `<linux/list.h>` and expects the implementation in `ctimap.c`.

## Integration Points
The SRCIMP manager in `ctsrc.c` allocates `struct imapper` arrays and uses this API to maintain hardware input mapping chains.

## Risks
Callers must initialize list heads and protect concurrent access. The callback can fail by return type but the current implementation ignores callback errors, so callers cannot rely on add/delete propagating hardware write failures.

## Test and Build Signals
Compilation validates struct visibility and function signatures. Runtime signal is stable SRC input routing after repeated map and unmap operations.
