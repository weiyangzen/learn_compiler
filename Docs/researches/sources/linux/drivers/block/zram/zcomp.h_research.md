# Research: sources/linux/drivers/block/zram/zcomp.h

## Purpose
This header defines zram's generic compression abstraction: shared parameter objects, per-stream execution state, request descriptors, backend operation callbacks, and the public dispatcher API used by the rest of the driver.

## Important APIs/Data Structures
- `ZCOMP_PARAM_NOT_SET`: sentinel for backend-specific defaulting.
- `struct zcomp_params`: immutable per-compressor shared configuration, including optional dictionary data, compression level, deflate-specific union fields, and backend-private `drv_data`.
- `struct zcomp_ctx`: backend-owned per-stream execution context pointer.
- `struct zcomp_strm`: per-CPU execution stream with mutex, temporary buffers, and `zcomp_ctx`.
- `struct zcomp_req`: canonical source/destination buffer descriptor for compression and decompression.
- `struct zcomp_ops`: backend vtable with compress/decompress, context lifecycle, parameter lifecycle, and backend name.
- `struct zcomp`: runtime compressor object holding per-CPU streams, chosen backend ops, parameters, and CPU-hotplug linkage.

## Control Flow
The header itself has no runtime flow, but it defines the contract that shapes runtime execution:
- backends preprocess shared parameters through `setup_params()`;
- CPU hotplug creates or destroys per-CPU contexts through `create_ctx()` and `destroy_ctx()`;
- callers borrow a `zcomp_strm`, invoke compress/decompress, and release the stream lock.

## Dependencies
- Includes `<linux/mutex.h>` for the stream lock.
- Expects Linux per-CPU and hlist types to be available to implementation files that instantiate `struct zcomp`.

## Integration Points
- All backend headers include this file so every algorithm shares one ABI.
- `zcomp.c` implements the APIs declared here and uses these structures to mediate between zram core logic and algorithm-specific code.
- The deflate backend specifically consumes the nested `struct deflate_params` union member defined here.

## Risks
- This header is the contract boundary for every zram backend; small field-layout changes ripple across all implementations.
- `drv_data` and `context` are intentionally opaque, so ownership and lifetime must stay documented by convention rather than type safety.
- The API assumes page-sized compression requests, which is enforced by callers rather than the types themselves.

## Test/Build Signals
- Build signals are broad because every backend includes this header; interface changes quickly surface as compile failures.
- Runtime signals appear indirectly through successful compressor creation, backend lookup, CPU-hotplug stream handling, and correct request-buffer sizing.
