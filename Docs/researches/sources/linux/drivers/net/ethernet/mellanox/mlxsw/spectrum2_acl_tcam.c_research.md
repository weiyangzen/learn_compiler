# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum2_acl_tcam.c

## Purpose

`spectrum2_acl_tcam.c` implements the ACL TCAM backend for Spectrum-2 and later ASICs that share the Spectrum-2 ACL model. It uses A-TCAM, manages ERP masks for C-TCAM compatibility paths, reserves and initializes KVDL action-set entries for default region actions, and supports action replacement and activity through flex action blocks.

## Important APIs/Data Structures

- `struct mlxsw_sp2_acl_tcam` stores the generic `mlxsw_sp_acl_atcam`, reserved KVDL base index, and reservation count.
- `struct mlxsw_sp2_acl_tcam_region` wraps an A-TCAM region and points to the generic region.
- `struct mlxsw_sp2_acl_tcam_chunk` and `struct mlxsw_sp2_acl_tcam_entry` wrap A-TCAM chunk/entry state. Entries also remember their `mlxsw_afa_block` for activity checks.
- `mlxsw_sp2_acl_ctcam_region_ops` maps C-TCAM insert/remove hooks to ERP mask get/put operations on the backing A-TCAM region.
- `mlxsw_sp2_acl_tcam_ops` exports key type `MLXSW_REG_PTAR_KEY_TYPE_FLEX2`, private sizes, A-TCAM callbacks, rehash hint callbacks, action replacement, and activity lookup.

## Control Flow

Global init reserves KVDL action-set entries for default actions. If firmware reports `ACL_MAX_DEFAULT_ACTIONS`, that resource sizes the reservation; otherwise max TCAM regions are used. It creates a temporary AFA block containing a continue action, writes that encoded action to each host-exposed TCAM region default action entry with `PEFA`, programs `PGCR` with the KVDL base, and initializes A-TCAM. Region init links generic region state to A-TCAM and passes C-TCAM region ops. Region association delegates to A-TCAM. Rehash hint callbacks delegate to A-TCAM. Entry add stores the rule action block and adds through A-TCAM; action replacement updates both the stored action block and the hardware entry; activity reads from the stored AFA block.

## Dependencies

The file depends on `spectrum.h`, `spectrum_acl_tcam.h`, and `core_acl_flex_actions.h`. It uses KVDL allocation/free APIs, AFA block creation/encoding/activity APIs, A-TCAM helper APIs, ERP mask management, and `PEFA`/`PGCR` register writes.

## Integration Points

`spectrum.c` selects these ops for Spectrum-2, Spectrum-3, and Spectrum-4. Generic ACL code calls the ops to allocate regions/chunks/entries for flower and related ACL profiles. This backend integrates directly with KVDL for action-set storage and with AFA for encoded actions and rule activity. It also provides rehash hints to generic TCAM logic so region rebuilds can preserve A-TCAM optimization state.

## Risks

- KVDL default-action reservation protects internal TCAM regions; an incorrect count can let host allocations overwrite device-used action sets or waste scarce KVDL space.
- Init writes default actions only for host-exposed max regions even if more default-action entries are reserved. That matches the code comment but depends on firmware semantics.
- The temporary AFA block is not committed, so callers rely on `mlxsw_afa_block_cur_set()` encoding being stable for PEFA writes.
- Activity lookup depends on the stored `act_block` pointer remaining valid for the entry lifetime and being updated on action replacement.
- ERP mask get/put must be balanced across C-TCAM insert/remove paths to avoid mask leaks.

## Test/Build Signals

Build signals include A-TCAM, ERP, AFA, KVDL, and register packer compatibility. Runtime signals include successful KVDL reservation, PEFA/PGCR programming during ACL init, ACL rule add/delete/replace on Spectrum-2+ hardware, rehash behavior under many masks, correct rule activity reporting, and KVDL cleanup during driver teardown.
