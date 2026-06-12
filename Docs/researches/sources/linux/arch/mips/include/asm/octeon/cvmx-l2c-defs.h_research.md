# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-l2c-defs.h

## Purpose
Defines the raw CSR map for the Octeon L2 cache controller. The header covers configuration, debug, performance counters, lock ranges, way partitioning, TAD-local counters, and ECC/error-reporting registers.

## Important APIs/Data Structures
- Core control macros include `CVMX_L2C_CFG`, `CVMX_L2C_CTL`, `CVMX_L2C_DBG`, `CVMX_L2C_LCKBASE`, `CVMX_L2C_LCKOFF`, and `CVMX_L2C_PFCTL`.
- Performance-related macros include `CVMX_L2C_PFCX`, `CVMX_L2C_TADX_PFCX`, and `CVMX_L2C_TADX_PRF`.
- Error and tag-inspection surfaces include `CVMX_L2C_ERR_TDTX`, `CVMX_L2C_ERR_TTGX`, and `CVMX_L2C_TADX_TAG`.
- Key unions are `cvmx_l2c_cfg`, `cvmx_l2c_ctl`, `cvmx_l2c_dbg`, `cvmx_l2c_pfctl`, `cvmx_l2c_tadx_prf`, `cvmx_l2c_tadx_tag`, `cvmx_l2c_err_tdtx`, `cvmx_l2c_err_ttgx`, `cvmx_l2c_lckbase`, and `cvmx_l2c_lckoff`.

## Control Flow
This file is declarative, but the register grouping reveals how higher-level code uses it. Software first configures controller-wide policy and optional partitioning, then arms performance counters, optionally inspects tags or debug state, and responds to data/tag ECC error reports through the error unions. Lock base and offset registers support a separate control path for pinning cache regions.

## Dependencies
- Includes `<uapi/asm/bitfield.h>` because its unions are expressed through `__BITFIELD_FIELD`.
- Depends on the Octeon CSR-addressing convention via `CVMX_ADD_IO_SEG`.
- Serves as the low-level backing contract for `cvmx-l2c.h` APIs.

## Integration Points
- Used by cache-performance tooling, cache-lock management, and low-level fault handling.
- TAD-local registers show that the file integrates with implementations that need per-bank or per-tag-and-data-section visibility rather than only global counters.
- Way-partitioning macros connect the cache controller to both CPU and I/O clients.

## Risks
- Debug and tag-inspection registers are typically serialized resources; misuse from multiple cores can create observation races or destructive side effects.
- Counter and partitioning fields are small, packed hardware contracts, so the chance of an apparently valid but semantically wrong write is high.
- TAD-scoped macros take block IDs and offsets, making bank-selection mistakes easy.

## Test/Build Signals
- Build-time coverage comes from successful inclusion of the bitfield definitions and macro references.
- Runtime signals include correct perf-counter readings, expected tag/lock behavior, and actionable ECC/error reports when the cache controller is stressed.
