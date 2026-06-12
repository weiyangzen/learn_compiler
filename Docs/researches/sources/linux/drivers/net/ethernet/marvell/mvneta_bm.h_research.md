# Research: sources/linux/drivers/net/ethernet/marvell/mvneta_bm.h

## Purpose
`mvneta_bm.h` is the public/internal interface for the Marvell NETA Buffer Manager support. It defines BM register layout, pool sizing constants, BM state structures, exported function prototypes, inline BPPI access helpers, and fallback stubs for builds without `CONFIG_MVNETA_BM`.

## Important APIs and Data Structures
- Register macros cover BM configuration, command, xbar target/attribute routing, per-pool base/read/write/size registers, and interrupt cause/mask registers.
- Pool constants define four hardware pools, minimum/default/maximum capacities, alignment rules, BPPI SRAM size, and receive-buffer sizing.
- `enum mvneta_bm_type` distinguishes free, long, and short pools.
- `struct mvneta_bm` stores mapped registers, clock and platform-device handles, BPPI genalloc/SRAM addresses, and the pool array.
- `struct mvneta_bm_pool` embeds `struct hwbm_pool` and tracks pool id, type, packet/buffer sizes, coherent BPPE storage, port map, and backpointer to `struct mvneta_bm`.
- Public prototypes expose pool lifecycle, refill/construct, get/put, and pool-use operations.
- `mvneta_bm_pool_put_bp()` and `mvneta_bm_pool_get_bp()` perform relaxed MMIO writes/reads into the BPPI window for a pool.

## Control Flow
This header does not implement full control flow, but it establishes the compile-time branch used by callers. When `CONFIG_MVNETA_BM` is enabled, callers link against real functions in `mvneta_bm.c` and use MMIO BPPI helpers. When disabled, the same names compile as no-op or benign-return stubs, allowing caller code to keep conditional complexity low.

## Dependencies
The structures and macros assume Linux kernel types such as `struct clk`, `struct platform_device`, `struct gen_pool`, `dma_addr_t`, `void __iomem`, and `struct hwbm_pool`. The receive-size macro depends on `NET_SKB_PAD`. The enabled path requires `CONFIG_MVNETA_BM`; the disabled path compiles without the implementation file.

## Integration Points
- `mvneta_bm.c` is the direct implementation consumer of all register and structure definitions.
- NETA Ethernet code can call the declared functions without duplicating BM register details.
- The BPPI helpers are the narrow integration point for pushing and pulling buffer physical addresses through the hardware pool access aperture.
- Device-tree/platform integration is represented indirectly by `mvneta_bm_get(struct device_node *node)`.

## Risks
- The fallback stubs can hide missing BM support at runtime unless callers explicitly handle `NULL` pools or disabled behavior.
- BPPI helpers accept `dma_addr_t` but write/read `u32`, matching the register width but requiring address-width assumptions to be valid.
- Register field macros use shifts based on pool id and do not validate range; callers must keep pool ids within `0..3`.
- `mvneta_bm_pool_refill()` is declared or stubbed here, but the listed implementation file does not define it, so its actual behavior is outside this subset.

## Test and Build Signals
- Header-level build signals are successful compilation in both enabled and disabled `CONFIG_MVNETA_BM` configurations.
- Static checks should catch missing includes/types, inconsistent prototypes, and misuse of inline stubs.
- Runtime validation for the enabled path should observe correct pool ids, aligned capacities and pointer arrays, and successful BPPI read/write interactions via the implementation.
