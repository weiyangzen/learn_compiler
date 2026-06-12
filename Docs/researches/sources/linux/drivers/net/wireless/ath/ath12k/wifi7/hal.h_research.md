# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal.h

## Purpose

`hal.h` is the Wi-Fi 7 ath12k HAL register and API contract for the common HAL implementation. It defines register base addresses, chip-table access macros, bit masks, ring constants, REO command/status structures, and prototypes for the shared functions implemented in `hal.c`.

## Important APIs/Data Structures

- Register address macros cover TCL, REO, CE, WBM, PPE, and shadow-register spaces. Many macros dereference `hal->regs` so a single code path can operate across chip register maps.
- Field masks define ring base size fields, MSI enable/address bits, SRNG enable/swap bits, CE length fields, WBM cookie-conversion bits, REO queue LUT controls, and REO command update masks.
- `struct hal_reo_status_queue_stats`, `struct hal_reo_status_flush_queue`, `struct hal_reo_status_flush_cache`, `struct hal_reo_status_unblock_cache`, `struct hal_reo_status_flush_timeout_list`, and `struct hal_reo_status_desc_thresh_reached` normalize REO status payloads.
- `struct hal_reo_status` wraps a uniform status header, loop count, and a union of parsed REO status variants.
- Function prototypes expose Wi-Fi 7 HAL initialization, SRNG programming, CE descriptor setup, WBM idle-list setup, REO LUT controls, cookie conversion, idle-link RBM lookup, and REO queue descriptor sizing.

## Control Flow

This header has no executable control flow, but it controls how executable code calculates MMIO addresses. Code first selects `hal->regs` during HAL initialization; macros such as `HAL_REO1_RING_BASE_LSB(hal)` then return the chip-specific offset. Offset helper macros derive per-ring register positions relative to the first ring base register. The REO command update bit definitions are designed so higher-level command builders can map generic `HAL_REO_CMD_UPD*` request flags into hardware descriptor fields.

## Dependencies

The header includes `../core.h`, `../hal.h`, and Wi-Fi 7 descriptor/TX/RX headers. It relies on Linux bit helpers such as `BIT()` and `GENMASK()` through included kernel headers. The prototypes depend on `struct ath12k_base`, `struct ath12k_hal`, `struct hal_srng`, descriptor structs from `hal_desc.h`, and RBM/encryption/ring enums from the generic ath12k HAL layer.

## Integration Points

`hal.c`, `hal_rx.c`, `hal_qcn9274.c`, and `hal_qcc2072.c` consume these macros and prototypes. Chip-specific register tables populate the fields referenced by the macros. The broader ath12k data path calls these functions through `struct hal_ops` and uses the common constants when constructing or parsing RX, TX, CE, REO, WBM, and PPE ring descriptors.

## Risks

- Several macros are simple arithmetic on register offsets; a mismatched register table field silently produces wrong MMIO addresses.
- Register macros that dereference `hal->regs` require `ath12k_wifi7_hal_init()` to have completed before use.
- The header defines chip-generic masks alongside chip-specific offset accessors; using a helper on a hardware generation with incompatible descriptor or register layout can corrupt rings.
- Constants such as `HAL_REO_QDESC_MAX_PEERID`, timeout defaults, and ring-size masks encode hardware policy and need hardware validation when new chips are added.

## Test/Build Signals

Compile signals include no duplicate macro conflicts with generic `../hal.h` and successful type resolution for every prototype. Runtime signals are indirect: SRNG register programming should hit valid addresses, REO command/status parsing should agree with descriptor sizes, and cookie-conversion plus WBM/REO ring flows should work across every chip table that uses these macros.
