# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum1_acl_tcam.c

## Purpose

`spectrum1_acl_tcam.c` implements the ACL TCAM backend for Spectrum-1 ASICs. It adapts the generic Spectrum ACL TCAM interface to the C-TCAM implementation and installs a catchall continue rule per region because Spectrum-1 uses a different TCAM/action model than later ASICs.

## Important APIs/Data Structures

- `struct mlxsw_sp1_acl_tcam_region` wraps `mlxsw_sp_acl_ctcam_region`, points back to the generic region, and stores catchall chunk/entry/rule information.
- `struct mlxsw_sp1_acl_tcam_chunk` and `struct mlxsw_sp1_acl_tcam_entry` wrap generic C-TCAM chunk and entry objects.
- `mlxsw_sp1_acl_ctcam_region_ops` provides no-op C-TCAM entry insert/remove hooks for Spectrum-1.
- `mlxsw_sp1_acl_tcam_ops` is the exported `struct mlxsw_sp_acl_tcam_ops` with key type `MLXSW_REG_PTAR_KEY_TYPE_FLEX`, zero TCAM-private size, C-TCAM-backed region/chunk/entry callbacks, unsupported action replacement, and register-based activity queries.

## Control Flow

TCAM init/fini are no-ops for global state. Region init calls `mlxsw_sp_acl_ctcam_region_init()` and then `mlxsw_sp1_acl_ctcam_region_catchall_add()`. Catchall setup creates a special catchall-priority C-TCAM chunk, creates an ACL rule info object, adds a continue action, commits it, and inserts the entry. Region fini deletes that catchall entry and finalizes the C-TCAM region. Normal rule insertion initializes chunks by priority and adds entries via `mlxsw_sp_acl_ctcam_entry_add()`. Activity lookup computes the C-TCAM entry offset and queries `PTCE2` with clear-on-read semantics.

## Dependencies

The file depends on kernel allocation helpers and internal `reg.h`, `core.h`, `spectrum.h`, and `spectrum_acl_tcam.h`. It uses generic ACL rule info/action APIs declared through `spectrum.h`, C-TCAM helpers from `spectrum_acl_tcam.h`, and `mlxsw_reg_query()` against the `PTCE2` register for activity.

## Integration Points

`spectrum.c` selects `mlxsw_sp1_acl_tcam_ops` for Spectrum-1. Generic ACL code allocates per-region, per-chunk, and per-entry private storage according to this ops table and calls the callbacks when TC flower or other ACL users create rules. The activity callback feeds rule statistics logic, while action replacement returns `-EOPNOTSUPP` to force callers to handle Spectrum-1 limitations.

## Risks

- Catchall rule setup is mandatory for correct region behavior. Failures must unwind the created rule info and chunk exactly.
- Action replacement is explicitly unsupported. Generic code must not assume replacement works uniformly across generations.
- Activity reads clear on read through `MLXSW_REG_PTCE2_OP_QUERY_CLEAR_ON_READ`; polling frequency affects observed activity.
- The no-op C-TCAM entry insert/remove hooks mean mask/resource accounting happens elsewhere for Spectrum-1. Changing generic C-TCAM expectations could break this backend.

## Test/Build Signals

Build signals include successful compilation with C-TCAM helpers and the generic ACL ops signature. Runtime signals include ACL region creation with catchall entries, successful flower rule add/delete on Spectrum-1, expected `-EOPNOTSUPP` for action replacement paths, and valid rule activity reporting via `PTCE2`.
