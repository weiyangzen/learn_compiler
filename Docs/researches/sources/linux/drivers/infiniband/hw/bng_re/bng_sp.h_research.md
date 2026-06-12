# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_sp.h

## Purpose
`bng_sp.h` defines the slow-path device-attribute contract for `bng_re`. It gives the rest of the driver a compact host-side representation of firmware resource limits and declares the function that fills it.

## Important APIs/Data Structures
- `struct bng_re_dev_attr` stores firmware version, GID capacity, QP/CQ/MR/MW/PD/AH/SRQ limits, inline-data limits, TQM allocation requirements, atomic support, capability flags, and max DPI.
- `FW_VER_ARR_LEN`, `BNG_RE_NUM_GIDS_SUPPORTED`, `BNG_RE_MAX_OUT_RD_ATOM`, `BNG_VAR_MAX_WQE`, and `BNG_VAR_MAX_SGE` are local normalization constants.
- `int bng_re_get_dev_attr(struct bng_re_rcfw *rcfw)` is the slow-path query function implemented by `bng_sp.c`.

## Control Flow
This header has no executable flow beyond compile-time definitions. Its layout dictates where `bng_re_get_dev_attr()` writes normalized firmware results and what later driver code can consume.

## Dependencies
It includes `bng_fw.h` for firmware-derived constants such as `BNG_MAX_TQM_ALLOC_REQ` and the `struct bng_re_rcfw` declaration context. It is consumed by slow-path implementation and any code that needs the queried device limits.

## Integration Points
`struct bng_re_dev_attr` is the bridge between firmware capability discovery and RDMA resource management. Consumers can use it for max counts, advertised capabilities, queue sizing, atomic support, and firmware version reporting.

## Risks
- Field type choices must match maximum values after firmware normalization; truncation would corrupt capability reporting.
- The struct is shared across source files, so adding fields requires coordinated initialization in `bng_sp.c`.
- Capability flags are raw firmware bitfields; consumers must use the correct helper macros for interpretation.

## Test/Build Signals
Compiler coverage should catch missing firmware constants or incompatible declarations. Runtime confidence depends on `bng_re_get_dev_attr()` fully initializing the struct before any user-visible query or resource allocation path reads it.
