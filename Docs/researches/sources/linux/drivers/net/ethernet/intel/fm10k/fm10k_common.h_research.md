# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_common.h

## Purpose
`fm10k_common.h` declares generic fm10k hardware helper APIs and defines safe MMIO read/write wrappers used by common, PF, VF, and higher-level driver code.

## Important APIs and Data Structures
- Declares PCI config and MMIO reads: `fm10k_read_pci_cfg_word()` and `fm10k_read_reg()`.
- Defines `FM10K_REMOVED(hw_addr)` to detect missing/unmapped hardware.
- Defines `fm10k_write_reg()` and `fm10k_write_sw_reg()` wrappers that use `READ_ONCE()` and skip writes when the target BAR pointer is removed.
- Defines `fm10k_write_flush()` as a safe read of `FM10K_CTRL`.
- Declares generic bus, invariant, queue, stats, and host-state APIs implemented in `fm10k_common.c`.

## Control Flow
The write macros conditionally perform MMIO writes only when the relevant address pointer is present. This makes many reset/remove paths tolerant of surprise device removal. The stats base macros provide simple inline mutations for 32-bit stats and unbinding state.

## Dependencies
- Includes `fm10k_type.h` for `struct fm10k_hw`, register constants, stats structures, and fm10k error/type definitions.
- Uses Linux MMIO primitives such as `writel()` and concurrency primitive `READ_ONCE()`.

## Integration Points
- Included directly by `fm10k_common.c` and indirectly by files that need low-level register access.
- PF/VF implementation files call the declared generic helpers through operation tables or direct calls.
- Safe register write macros are foundational for PCI remove, reset, and error paths.

## Risks
- The removed-device check prevents writes but does not by itself serialize teardown; callers still need correct lifetime management for `hw_addr` and `sw_addr`.
- Macros evaluate arguments in a statement block; callers should avoid side-effect-heavy arguments even though the common fields are only used predictably.
- `fm10k_write_flush()` reads `FM10K_CTRL`; using it for registers with clear-on-read semantics would be unsafe, so the chosen register matters.

## Test and Build Signals
- Build catches mismatches with `fm10k_common.c` implementations.
- Runtime signals include stable behavior during surprise removal or reset, absence of MMIO faults after BAR teardown, and correct generic helper linkage for PF/VF operation tables.
