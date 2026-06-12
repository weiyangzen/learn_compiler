# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh_internal.h

## Purpose

`hw_atl_llh_internal.h` is the internal Atlantic register map used by the low-level helper implementation. It defines register addresses, bit masks, inverse masks, shifts, widths, defaults, and indexed address formulas for the Atlantic hardware blocks. This file is not a policy layer; it is a generated-style hardware contract consumed by `hw_atl_llh.c` and selected utility paths.

The map covers temperature sense, SMBus, global semaphores and resets, statistics counters, interrupts, RX/TX DMA descriptor blocks, RX packet buffers and filters, RSS, VLAN/Ethertype/L3/L4 filters, LRO/LSO/checksum offload controls, TX scheduling and rate controls, MSM indirect access, PCI reset-disable controls, PCS PTP clock registers, MCP interrupt forcing, MDIO registers, scratchpads, and firmware semaphore IDs.

## Important APIs/Data Structures

The file exports preprocessor macros rather than C functions or structs. Important macro patterns include:

- Fixed register addresses: `HW_ATL_TS_READY_ADR`, `HW_ATL_ITR_ISRLSW_ADR`, `HW_ATL_GLB_SOFT_RES_ADR`, `HW_ATL_MSM_REG_RD_DATA_ADR`.
- Bitfield metadata groups: `*_ADR`, `*_MSK`, `*_MSKN`, `*_SHIFT`, `*_WIDTH`, and sometimes `*_DEFAULT`.
- Indexed address formulas: `HW_ATL_GLB_CPU_SEM_ADR(semaphore)`, `HW_ATL_RDM_DESCDEN_ADR(descriptor)`, `HW_ATL_RX_DMA_DESC_*_ADR(descriptor)`, `HW_ATL_RPFL2UC_*_ADR(filter)`, `HW_ATL_TDM_DESC_*_ADR(descriptor)`, and many traffic-class/filter/rate variants.
- Firmware semaphore IDs: `HW_ATL_FW_SM_MDIO`, `HW_ATL_FW_SM_RAM`, `HW_ATL_FW_SM_RESET1`, and `HW_ATL_FW_SM_RESET2`.

The macros encode the valid hardware ranges in comments, for example descriptor ranges, queue ranges, filter counts, and stride sizes. Those comments are an important part of the effective contract because the C helper layer generally does not enforce them.

## Control Flow

There is no runtime control flow. Compile-time macro expansion drives behavior:

1. `hw_atl_llh.c` selects an address macro and optional mask/shift macros.
2. Indexed macros compute addresses by adding `index * stride` to a base.
3. Generic MMIO helpers use the expanded constants to read, write, or modify bitfields.

The file's organization mirrors hardware blocks, so dependent code can keep helper implementation grouped by register domain.

## Dependencies

This header has no external include dependency beyond normal compiler preprocessing. It is consumed by:

- `hw_atl_llh.c` for almost all named register helper implementations.
- `hw_atl_utils.c` for reset, firmware, semaphore, and chip-feature paths that need selected register constants directly.

The header depends semantically on Atlantic hardware documentation or generated register data. The correctness of every LLH accessor that uses these macros depends on this file's constants matching the silicon revision behavior expected by callers.

## Integration Points

The primary integration point is the low-level helper implementation. Higher-level Atlantic code should generally use `hw_atl_llh.h` functions, while this file remains an internal detail for code that must manipulate reset, firmware, or semaphore registers directly.

Several macros are directly relevant to firmware utility integration:

- `HW_ATL_GLB_SOFT_RES_*` and reset-disable macros participate in soft reset paths.
- `HW_ATL_GLB_CPU_SEM_ADR` and firmware semaphore IDs gate mailbox/RAM/MDIO/reset operations.
- Scratchpad and MDIO macros support mailbox discovery, firmware handshakes, and PHY access.
- PTP clock macros support timestamp reads.

## Risks

- A wrong address, mask, or shift breaks hardware behavior while still compiling cleanly.
- Indexed address macros do not enforce bounds. Passing out-of-range indices can produce valid-looking but wrong MMIO addresses.
- Duplicate or overlapping macro definitions require care. Some addresses are intentionally shared by multiple fields, but accidental overlap would be hard to detect by compilation alone.
- Generated naming inconsistencies and typo-like names such as `DEFALT` in a few macros can confuse future edits, especially if code later expects uniform macro names.
- Hardware revision differences are mostly handled outside this file; using a macro with the wrong revision assumptions can cause subtle failures.

## Test/Build Signals

Build signals are limited to preprocessing and compile-time resolution: missing macros, syntax errors, and type/context mistakes in consumers. Most errors in this file are semantic and require hardware validation.

Useful runtime signals include successful reset, firmware mailbox access, descriptor-ring setup, interrupt delivery, RSS/filter programming, VLAN and L3/L4 filtering, offload behavior, MDIO operations, PTP clock reads, and statistics counter reads. Static checks can scan indexed macro call sites for range validation and compare macro groups for mask/shift consistency.
