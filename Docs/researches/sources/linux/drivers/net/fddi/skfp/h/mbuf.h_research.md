# Research: sources/linux/drivers/net/fddi/skfp/h/mbuf.h

## Purpose
This header defines the small SMT mbuf abstraction used by the SKFP station-management and hardware-module code for internal SMT frame buffers.

## Important APIs/Data Structures
`struct s_mbuf` contains a next pointer, data offset, data length, optional PCI use count, and a fixed `M_SIZE` byte data array. `SMbuf` is the typedef used throughout the driver. Compatibility macros map `sm_*` names to generic `m_*` names unless `NO_STD_MBUF` is defined.

Macros `smtod()` and `smtodoff()` convert an `SMbuf` plus offset into a typed pointer for frame parsing or construction. `MAX_MBUF` defaults to 4 unless overridden.

## Control Flow
There is no executable flow. SMT and ESS code allocate buffers through external helpers, set `sm_off` and `sm_len`, then use `smtod()` to write SMT headers and parameters into `sm_data`.

## Dependencies
The header assumes SKFP integer types such as `u_int` are available before inclusion. It is included directly by `hwmtm.h` and indirectly by `cmtdef.h` prototype declarations.

## Integration Points
`ess.c` uses `SMbuf` to copy RAF frames, build replies, and queue local SBA replies. SMT frame builders and send paths use the same structure. HWM state in `hwmtm.h` keeps queues of LLC and SMT `SMbuf` objects.

## Risks
`smtod()` performs unchecked pointer arithmetic, so callers must ensure `sm_off` and `sm_len` fit within `M_SIZE`. The fixed buffer size is large enough for FDDI frames but small pool defaults can exhaust during bursts. The compatibility aliasing can obscure whether code is using standard mbuf names or SKFP-specific names.

## Test/Build Signals
Build coverage should confirm all users agree on `NO_STD_MBUF`, `MAX_MBUF`, and PCI use-count fields. Runtime checks should exercise SMT buffer allocation/free, offset conversion for SMT headers, RAF frame copy length, and mbuf pool exhaustion handling.
