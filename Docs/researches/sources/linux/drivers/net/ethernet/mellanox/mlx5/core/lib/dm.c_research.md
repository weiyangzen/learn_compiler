# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/dm.c

## Purpose
Manages mlx5 device memory software ICM address ranges. It tracks free/allocated blocks for steering, header modify, header modify pattern, and software encap ICM regions, and creates/destroys corresponding SW_ICM general objects.

## Important APIs/Data Structures
`struct mlx5_dm` owns a spinlock and per-region allocation bitmaps. Public APIs are `mlx5_dm_create()`, `mlx5_dm_cleanup()`, `mlx5_dm_sw_icm_alloc()`, and `mlx5_dm_sw_icm_dealloc()`. Allocation returns a physical ICM address and firmware object ID for a requested `enum mlx5_sw_icm_type`.

## Control Flow
Create checks SW_ICM general object capability, allocates the manager, and conditionally allocates bitmaps for each supported device memory region. Allocation validates length power-of-two and block alignment, selects the region bitmap/start/size by type, finds an aligned zero area under spinlock, marks it allocated, sends CREATE_GENERAL_OBJECT for SW_ICM, and rolls back the bitmap on command failure. Deallocation destroys the firmware object first, computes the block index from the address, then clears the bitmap under spinlock. Cleanup warns if any bitmap is non-empty before freeing it.

## Dependencies
Depends on mlx5 capability fields for device memory regions and SW ICM object support, mlx5 command execution, Linux bitmap allocation/search helpers, and spinlocks.

## Integration Points
Flow steering and related mlx5 features allocate SW ICM through this manager when firmware exposes software-owned ICM memory. The returned object IDs and addresses are used by hardware object setup outside this file.

## Risks
Allocation assumes `length` is nonzero, power-of-two, and a multiple of the SW ICM block size. Capability size fields are used in shifts, so invalid firmware values could be hazardous. Deallocation clears the bitmap only after successful destroy; command failure leaves allocation marked in-use. Cleanup only warns on leaks.

## Test/Build Signals
Test create on devices with no SW_ICM support and with partial region support. Exercise allocation alignment, unsupported type, exhausted bitmap, command failure rollback, deallocation, and cleanup leak warnings. Exported allocation/deallocation symbols should resolve for module users.
