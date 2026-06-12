# Research: sources/linux/drivers/net/ethernet/microsoft/mana/shm_channel.c

## Purpose
`shm_channel.c` implements the MANA shared-memory channel protocol used by a VF to ask the PF/hardware to establish or destroy the hardware communication channel. It packs queue addresses and control information into a 256-bit shared memory aperture and waits for ownership/response transitions.

## Important APIs/data structures
The public functions are `mana_smc_init()`, `mana_smc_setup_hwc()`, and `mana_smc_teardown_hwc()`. The key local protocol type is `union smc_proto_hdr`, whose bitfields encode message type, version, request/response direction, status, reset request, and ownership.

Important constants include `SMC_MSG_TYPE_ESTABLISH_HWC`, `SMC_MSG_TYPE_DESTROY_HWC`, `SMC_LAST_DWORD`, `SMC_APERTURE_DWORDS`, `SMC_BASIC_UNIT`, `SHMEM_VF_RESET_STATE`, `PAGE_FRAME_L48_MASK`, and `VECTOR_MASK`.

## Control flow
`mana_smc_init()` stores the device pointer and mapped shared-memory base in `struct shm_channel`.

`mana_smc_setup_hwc()` first waits until the VF owns the shared memory. It validates that EQ, CQ, RQ, and SQ addresses are page aligned and that the EQ MSI-X index fits in 16 bits. It then packs the low 48 page-frame bits of all four addresses, the high 4 bits of each address, the vector number, and a protocol header into a 32-byte buffer. Writing the final dword transfers ownership to the PF/hardware. The function then reads and validates the response.

`mana_smc_teardown_hwc()` waits for VF ownership, writes only the destroy protocol header into the final shared-memory dword, and waits for a validated destroy response. The teardown response is required before software frees channel memory because hardware must invalidate its memory state first.

## Dependencies
This file depends on `<net/mana/gdma.h>` and `<net/mana/shm_channel.h>` for channel layout constants, `struct shm_channel`, and address helpers such as `MANA_PFN()` and `MANA_PAGE_ALIGNED()`.

It uses Linux MMIO accessors `readl()` and `writel()`, `usleep_range()` polling delays, device logging, and standard errno values.

## Integration points
The shared-memory channel is the bootstrap path for the higher-level hardware channel. It is used before normal GDMA request/response queues are fully available and is therefore a low-level integration point between VF software, PF ownership, MSI-X vector selection, and queue memory addresses.

Reset-aware behavior is integrated through the `reset_vf` flag. During reset, a read value of all ones is accepted as a reset state and can terminate polling/response handling without normal header validation.

## Risks
The address packing format is compact and hardware-defined. Any change to frame address ordering, high-bit packing, vector position, endian assumptions, or final-dword write ordering can prevent HWC establishment.

Polling uses a fixed upper bound of roughly 20 seconds. If ownership does not flip, setup or teardown fails with `-ETIMEDOUT`; callers must avoid freeing live hardware memory before a teardown response is observed.

The bitfield layout of `union smc_proto_hdr` is part of the hardware data contract. It is documented as naturally aligned rather than packed, so portability relies on the expected compiler layout for this target kernel ABI.

## Test/build signals
Build signals include availability of `SMC_*` constants and `struct shm_channel` definitions from the MANA headers, plus clean type checking for `void __iomem *` arithmetic and MMIO access.

Runtime signals include successful HWC setup and teardown, setup rejection for unaligned queue addresses or out-of-range MSI-X vectors, timeout behavior when the PF does not release ownership, reset handling when shared memory reads as `0xffffffff`, and error logs for wrong response type/version/direction or nonzero status.
