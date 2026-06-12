# Research: sources/linux/drivers/gpu/drm/radeon/uvd_v3_1.c

## Purpose
`uvd_v3_1.c` contains the UVD 3.1 semaphore packet variant. It is a narrow generation-specific override for how wait/signal commands are encoded on the UVD ring.

## Important APIs/Data Structures
- `uvd_v3_1_semaphore_emit()` is the only exported function in this file.
- It consumes `struct radeon_device`, `struct radeon_ring`, and `struct radeon_semaphore`.
- It writes `UVD_SEMA_ADDR_LOW`, `UVD_SEMA_ADDR_HIGH`, and `UVD_SEMA_CMD` packets.

## Control Flow
- The function derives the semaphore GPU address, writes low and high address packet fields using right-shifted bit slices, and writes a command word.
- The command word always includes `0x80` and then ORs in `1` for wait or `0` for signal.
- It returns `true` unconditionally after writing the packets.

## Dependencies
- Includes `radeon.h`, `radeon_asic.h`, and `nid.h`.
- Relies on Radeon ring packet helpers and Northern Islands UVD register definitions.

## Integration Points
- Plugged into ASIC ring/semaphore callbacks for UVD 3.1 hardware.
- Shares the surrounding UVD lifecycle and fence handling with other UVD generation files.

## Risks
- The `0x80` command flag is generation-specific; using this helper on the wrong UVD generation would change semaphore semantics.
- The function assumes the caller supplies a valid ring lock and enough ring space.

## Test/Build Signals
- Build validation is symbol resolution through Radeon ASIC tables.
- Runtime validation is semaphore-based synchronization between UVD and other rings, especially decode workloads using inter-ring sync.
