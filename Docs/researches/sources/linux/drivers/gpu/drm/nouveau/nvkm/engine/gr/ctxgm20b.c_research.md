# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm20b.c

## Purpose
`ctxgm20b.c` provides a GM20B-specific context generation main routine and function table for NVIDIA's integrated Maxwell GPU. It follows the GK20A custom-main pattern but uses GM107/GM200 Maxwell helpers and sizing.

## Important APIs/Data Structures
- `gm20b_grctx_generate_main(struct gf100_gr_chan *chan)` is the main generation sequence.
- `gm20b_grctx` is the exported `gf100_grctx_func`.
- The main routine uses `struct gf100_gr`, `struct gf100_gr_chan`, `struct nvkm_device`, topology fields such as `gpc_nr`, `tpc_total`, and `tpc_nr[]`, and callback pointers from `gr->func->grctx`.
- It calls `gm200_grctx_generate_smid_config()` after programming topology masks.

## Control Flow
The main sequence restores saved MMIO, waits for idle, clears the idle timeout register, emits attribute CB and attribute state, runs common unknown setup, floorsweeps, clears skip-table registers, writes GPC/TPC topology, mirrors a register value from `0x410108` into `0x408908` with bit 31 set, builds and writes a packed TPC mask into `0x4041c4`, writes SMID configuration through GM200 logic, restores timeout, applies method state, applies ICMD, and patches pagepool and bundle buffer addresses.

## Dependencies
- Includes `ctxgf100.h`.
- Reuses GK104 unknown setup, GM107 bundle/pagepool/attribute/attribute-CB/SM-ID logic, GM200 SMID config, and GF117 ROP mapping.
- Uses `nvkm_rd32()`, `nvkm_wr32()`, and `nvkm_mask()` through the common device.

## Integration Points
- `gm20b_grctx` is selected by GM20B GR code and supplies integrated-GPU-specific sizing: bundle size `0x1800`, token limit `0x1c0`, pagepool size `0x8000`, and Maxwell attribute counts.
- The file integrates GM200 topology logic into the integrated GM20B custom main path.
- It does not provide table packs; it relies on common method/bundle data already present on the GR object.

## Risks
- The direct register sequence is order-sensitive, especially idle waits, timeout restore, and topology programming.
- The packed TPC mask uses a fixed four-bit stride per GPC in this file, unlike GM200's use of `gr->func->tpc_nr`; this is chip-specific and should not be generalized casually.
- Reading `0x410108` and ORing bit 31 into `0x408908` depends on a live hardware state source.

## Test/Build Signals
- Build should confirm the GM200 and GM107 helper references resolve.
- Runtime validation requires GM20B channel creation, context switching, method submission, and shader work.
- Suspicious signals include idle wait failures, bad topology masks, and failures after the pagepool/bundle context patch stage.
