# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/shm_ipc_defs.h

## Purpose
`shm_ipc_defs.h` defines the fixed shared-memory register layout and flag bits used by qtnfmac shared-memory IPC.

## Important APIs/data structures
- Region sizing constants: `QTN_IPC_REG_HDR_SZ` is 32 bytes, `QTN_IPC_REG_SZ` is 4096 bytes, and `QTN_IPC_MAX_DATA_SZ` is the remaining payload size.
- `enum qtnf_shm_ipc_region_flags` defines `QTNF_SHM_IPC_NEW_DATA` and `QTNF_SHM_IPC_ACK`.
- `struct qtnf_shm_ipc_region_header` contains little-endian `flags` and `data_len`.
- `union qtnf_shm_ipc_region_headroom` pads the header to the fixed 32-byte headroom.
- `struct qtnf_shm_ipc_region` combines headroom and payload data.

## Control flow
This header has no executable control flow. `shm_ipc.c` reads and writes `flags` and `data_len`, then copies payload bytes through the `data` array.

## Dependencies
It includes `<linux/types.h>` and depends on kernel `BIT()` and packed-structure support from normal kernel include context. Consumers require MMIO-safe accessors because the structures are normally mapped as `__iomem`.

## Integration points
- `shm_ipc.h` embeds `struct qtnf_shm_ipc_region __iomem *` in the IPC endpoint.
- `shm_ipc.c` validates this layout with build-time assertions and uses the size constants for bounds checks.
- Bus/platform code maps this region from the device and passes it into IPC init.

## Risks
- The layout is a firmware ABI; changing sizes, packing, or flag bits breaks peer interpretation.
- `data_len` is 16-bit while the region is 4096 bytes, which is adequate here but still requires explicit bounds checks.
- The header uses little-endian fields in an MMIO structure, so direct CPU dereferences would be unsafe on some architectures.

## Test/build signals
- `shm_ipc.c` build-time assertions confirm data starts at offset 32 and total size stays within 4096 bytes.
- Runtime tests should check maximum payload size, zero payload rejection, ACK flag handling, and both endian-clean compile diagnostics and sparse `__iomem` warnings.
