# Research: sources/linux/drivers/acpi/riscv/rhct.c

## Purpose
This file parses the RISC-V Hart Capabilities Table (RHCT) for runtime queries. It exposes helpers to retrieve a CPU’s ISA string and cache-block-operation sizes derived from RHCT hart-info references.

## Important APIs/Data Structures
- `acpi_get_rhct()` caches the RHCT table mapping for runtime reuse.
- `acpi_get_riscv_isa()` locates the ISA string associated with a Linux CPU by translating through the ACPI CPU UID.
- `acpi_get_cbo_block_size()` aggregates CBOM/CBOZ/CBOP sizes across hart-info nodes.
- `acpi_parse_hart_info_cmo_node()` parses CMO references attached to one hart-info node.

## Control Flow
- Runtime callers can pass `NULL` to use the cached RHCT table or pass an early-boot table mapping explicitly.
- ISA lookup first gets the ACPI CPU UID, then walks RHCT nodes until it finds a matching `HART_INFO` node and an associated `ISA_STRING` reference.
- Cache-block-size lookup walks all `HART_INFO` nodes, follows their offsets to `CMO` nodes, and records consistent block sizes while warning if harts disagree.

## Dependencies
- Depends on ACPI RHCT table definitions and `acpi_get_cpu_uid()` from the generic ACPI CPU layer.
- Uses `BUG_ON(acpi_disabled)` for the ISA helper, assuming callers only use it in valid ACPI environments.

## Integration Points
- This file provides table-derived CPU capability data to RISC-V architecture code that needs ISA strings or cache-management operation sizing at runtime.

## Risks
- It trusts RHCT node offsets enough to walk by pointer arithmetic; malformed tables remain a firmware risk.
- Inconsistent CMO sizes across harts only generate warnings and keep the first observed size, which is compatibility-friendly but potentially misleading.

## Test/Build Signals
- Runtime behavior depends on RHCT presence; missing-table handling is explicit through `pr_warn_once("No RHCT table found")`.
- Useful tests include single-hart and multi-hart RHCT tables, missing ISA references, and inconsistent CMO data.
