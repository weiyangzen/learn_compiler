# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.h

## Purpose
This header exposes the multicast-router TCAM backend to the rest of the Spectrum driver. It is intentionally small: it includes the core Spectrum and MR interfaces and declares the backend ops object.

## Important APIs/Data Structures
- `extern const struct mlxsw_sp_mr_ops mlxsw_sp_mr_tcam_ops;` is the only exported symbol.
- The concrete route and private structures are hidden in `spectrum_mr_tcam.c`.

## Control Flow
The main driver can pass `&mlxsw_sp_mr_tcam_ops` to `mlxsw_sp_mr_init()`. From that point the MR core calls backend callbacks for route create/update/stats/incremental changes/destroy and finalization.

## Dependencies
The header depends on `spectrum.h` and `spectrum_mr.h` for `struct mlxsw_sp_mr_ops` and base Spectrum declarations.

## Integration Points
- Connects the generic MR core to the TCAM/AFA/KVDL implementation.
- Generation-specific TCAM details remain behind `mlxsw_sp->mr_tcam_ops`, which the C file consumes internally.

## Risks
- Because the header exposes only one ops object, backend selection is coarse. Any alternate backend would need a new exported ops object or separate selection mechanism.
- Consumers must initialize `mlxsw_sp->mr_tcam_ops` before using this backend, even though that requirement is not visible in this header.

## Test/Build Signals
- Build coverage ensures `mlxsw_sp_mr_tcam_ops` matches `struct mlxsw_sp_mr_ops`.
- Integration tests should verify driver initialization chooses this backend only when lower-level TCAM ops and required resources are available.
