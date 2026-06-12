# Research: sources/linux/tools/perf/util/mem-info.h

## Purpose
`mem-info.h` defines the `struct mem_info` container used to carry resolved instruction/data address metadata and raw memory data-source bits for perf memory samples.

## Important APIs/Data Structures
- `struct mem_info` contains `iaddr`, `daddr`, `data_src`, and a refcount.
- Accessors `mem_info__iaddr()`, `mem_info__daddr()`, `mem_info__data_src()`, and `mem_info__const_data_src()` expose refchecked fields.
- Lifetime APIs `mem_info__new()`, `mem_info__clone()`, `mem_info__get()`, `mem_info__put()`, and `mem_info__zput()` are declared or defined inline.

## Control Flow
The header provides inline field access and zero-put behavior. Runtime allocation and destruction are implemented in `mem-info.c`; consumers fill the address and data-source fields after allocation, then release the object through put/zput.

## Dependencies
- Includes Linux refcount and `linux/perf_event.h` for `union perf_mem_data_src`.
- Includes `internal/rc_check.h` and `map_symbol.h`.

## Integration Points
- Used by `machine.c` to populate resolved memory sample state.
- Used by `mem-events.c` to decode, format, and aggregate memory data-source fields.
- Carries `addr_map_symbol` objects, tying memory analysis back to map and symbol resolution.

## Risks
- Accessors assume non-NULL `mem_info` pointers.
- The object combines owned references for maps/threads with borrowed symbols through `addr_map_symbol`; consumers must follow helper lifetime rules.

## Test/Build Signals
- Header compile tests should cover users that only need accessors and users that allocate/clone objects.
- RC checking builds should validate all field access goes through `RC_CHK_ACCESS()`.
