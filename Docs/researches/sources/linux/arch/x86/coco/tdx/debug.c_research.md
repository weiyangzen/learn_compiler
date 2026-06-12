# Research: sources/linux/arch/x86/coco/tdx/debug.c

## Purpose
This file provides boot-time logging helpers that decode TDX guest attribute and TD control bitmasks into readable strings. It is strictly diagnostic support for `tdx.c`.

## Important APIs/Data Structures
- Lookup tables: `tdx_attributes[]` and `tdcs_td_ctls[]`, indexed by bit positions.
- Public init-only helpers: `tdx_dump_attributes(u64 td_attr)` and `tdx_dump_td_ctls(u64 td_ctls)`.

## Control Flow
Each helper prints a fixed prefix, iterates the corresponding string table, emits names for set bits, clears handled bits from the working mask, and finally prints any remaining unknown bits as a hex residue. This lets new or unexpected module attributes remain visible in logs even if the table is incomplete.

## Dependencies
- Uses `ARRAY_SIZE`, `BIT()`, and `pr_info()`/`pr_cont()`.
- Consumes TDX bit definitions from `asm/tdx.h`.

## Integration Points
- `tdx_announce()` in `tdx.c` calls these helpers after `TDG_VP_INFO` and `TDG_VM_RD(TDCS_TD_CTLS)` to report the guest environment during early boot.
- No standalone users are visible in the listed subset.

## Risks
- Tables are manually curated; newly added TDX bits will show up only as `unknown:` until the tables are updated.
- This is init-only observability, so stale output can mislead debugging without affecting functionality.

## Test/Build Signals
- Build signal is successful compilation against current `asm/tdx.h` bit definitions.
- Runtime signal is the presence of readable `tdx: Attributes:` and `tdx: TD_CTLS:` boot logs.
