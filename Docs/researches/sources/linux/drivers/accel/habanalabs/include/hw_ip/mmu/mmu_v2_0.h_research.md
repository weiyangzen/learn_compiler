# Research: sources/linux/drivers/accel/habanalabs/include/hw_ip/mmu/mmu_v2_0.h

## Purpose
Defines the address-bit layout for MMU v2.0, including separate slicing for 4K and 64K pages plus a distinct `DHOP` scheme.

## Important APIs/Data Structures
- 4K masks and shifts: `HOP0_MASK_4K` through `HOP5_MASK_4K`, and `HOP0_SHIFT_4K` through `HOP5_SHIFT_4K`.
- 64K masks and shifts: `HOP0_MASK_64K` through `HOP5_MASK_64K`, and `HOP0_SHIFT_64K` through `HOP5_SHIFT_64K`.
- `DHOP0_MASK` through `DHOP4_MASK` and corresponding shifts define a different addressing view, likely for device-side or direct-hop traversal.

## Control Flow
No executable control flow is present. Consumers choose the 4K, 64K, or `DHOP` decomposition path based on mapping granularity and then derive per-hop indexes from the supplied masks and shifts.

## Dependencies
- Intended to complement `mmu_general.h`.
- Requires external map/unmap logic to decide which page size mode applies.

## Integration Points
- MMU walkers can branch on page size and use the matching macro family.
- Hardware-specific translation code can use the `DHOP` definitions for special mappings or alternative walkers.

## Risks
- The presence of multiple slicing schemes increases the chance of mixing masks and shifts from incompatible modes.
- There are no register offsets here, so users must combine these macros with another revision-specific programming path correctly.

## Test/Build Signals
- Build signal is inclusion by v2.0 MMU support code.
- Runtime validation comes from correct translation behavior for both 4K and 64K mappings and no aliasing across hop indexes.
