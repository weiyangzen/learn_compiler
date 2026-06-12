# Research: sources/linux/drivers/crypto/caam/intern.h

## Purpose
This header contains the CAAM driver’s shared private state and compile-time glue. It defines job-ring/controller private structs, queue sizing constants, optional subsystem init/exit shims, and DMA mask selection logic.

## Important APIs/Data Structures
- Ring sizing constants: `JOBR_DEPTH`, `THRESHOLD`, `CRYPTO_ENGINE_MAX_QLEN`.
- `struct caam_jrentry_info`, `struct caam_jr_state`, `struct caam_jr_dequeue_params`, `struct caam_drv_private_jr`.
- `struct caam_ctl_state`, `struct caam_drv_private`.
- Optional subsystem hooks with Kconfig-controlled inline fallbacks: `caam_algapi_*`, `caam_pkc_*`, `caam_rng_*`, `caam_prng_*`, `caam_qi_algapi_*`.
- `caam_get_dma_mask()`: device- and architecture-aware DMA aperture selection.

## Control Flow
The header itself has little runtime logic beyond the inline DMA-mask selector and the many Kconfig fallbacks that collapse absent subsystems to empty functions. At runtime, nearly all CAAM modules exchange state through the private structs declared here.

## Dependencies
- `ctrl.h` for `caam_dpaa2`.
- `crypto/engine.h` for the per-JR crypto-engine pointer.
- Many struct member types come from CAAM register headers and kernel core types available through includers.

## Integration Points
- Central internal contract shared by `ctrl.c`, `jr.c`, `debugfs.c`, RNG code, and QI code.
- Kconfig fallbacks allow higher-level modules to call subsystem init/exit helpers unconditionally.

## Risks
- This file is a coupling hotspot; changes to private structs ripple across most of the CAAM backend.
- The inline subsystem stubs can hide missing feature enablement if callers assume a backend actually initialized.

## Test/Build Signals
- Successful compilation across many CAAM translation units is the main build signal.
- Runtime behavior depends on the correctness of struct layout and Kconfig gating.
