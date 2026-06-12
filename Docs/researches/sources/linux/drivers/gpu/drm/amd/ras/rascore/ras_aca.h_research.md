# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_aca.h

## Purpose

This header defines rascore's ACA data model and public ACA APIs. It describes MCA register indices, hardware-IP matching metadata, ECC count hierarchy, ACA block descriptors, IP-specific function hooks, and the ACA subsystem context.

## Important APIs/Data Structures

- `enum ras_aca_reg_idx` names MCA register slots such as IPID, status, address, misc, config, syndrome, and DESTAT.
- `enum aca_ecc_hwip` identifies hardware blocks that ACA decoding can match.
- `struct aca_bank_reg` stores raw MCA bank register values.
- `struct aca_ecc_info`, `struct aca_bank_ecc`, `struct aca_ecc_count`, `struct aca_xcd_ecc`, `struct aca_aid_ecc`, `struct aca_socket_ecc`, and `struct aca_block_ecc` form the ECC accounting hierarchy.
- `struct aca_bank_hw_ops`, `struct aca_block_info`, and `struct aca_block` describe how a block matches and parses banks.
- `struct ras_aca_ip_func` exposes IP-version-specific ACA block-info tables.
- Declares ACA lifecycle, count query, clear, update, and fatal-flag APIs.

## Control Flow

- IP-specific ACA files provide `ras_aca_ip_func` tables populated with `aca_block_info` entries.
- `ras_aca_sw_init()` builds runtime `aca_block` instances from these descriptors.
- Update and query functions use the structures declared here to parse banks and aggregate ECC counts.

## Dependencies

- Depends on rascore block and error enums from `ras.h`.
- Depends on manager-provided maximum socket/AID/XCD dimensions.
- The public functions require `struct ras_core_context`.

## Integration Points

- Included by `ras.h`, `ras_aca.c`, and IP-specific ACA implementations.
- Provides data structures consumed by RAS command handlers for block ECC queries.
- Bridges MP1 MCA bank dumps to block-level ECC accounting.

## Risks

- Dimension constants and nested ECC arrays must match hardware topology or counts can be dropped/misattributed.
- Function pointers in `aca_bank_hw_ops` are required for accurate matching/parsing of block-specific bank data.
- Register-index enum changes must stay synchronized with MP1 dump register ordering.

## Test/Build Signals

- Build signal: generic and IP-specific ACA files compile against these structures and function declarations.
- Runtime signal: per-block ECC counts can be queried and cleared without invalid block or topology errors.
