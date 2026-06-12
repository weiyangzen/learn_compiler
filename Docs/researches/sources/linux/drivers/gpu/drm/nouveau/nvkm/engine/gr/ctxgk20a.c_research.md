# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk20a.c

## Purpose
`ctxgk20a.c` defines a Tegra GK20A-specific GR context generation path. Unlike the larger table files, it supplies a custom `.main` routine that sequences MMIO restore, attribute setup, floorsweeping, register writes, method setup, ICMD setup, pagepool setup, and bundle setup for this integrated Kepler GPU.

## Important APIs/Data Structures
- `gk20a_grctx_generate_main(struct gf100_gr_chan *chan)` is the chip-specific context generation routine.
- `gk20a_grctx` is the exported `gf100_grctx_func`.
- The routine uses `struct gf100_gr_chan`, `struct gf100_gr`, `struct nvkm_device`, and the selected `gf100_grctx_func` callbacks.
- Important helper calls include `gf100_gr_mmio`, `gf100_gr_wait_idle`, `gf100_grctx_generate_floorsweep`, `gf100_gr_mthd`, and `gf100_gr_icmd`.

## Control Flow
The main routine first applies saved software context MMIO and waits for idle. It temporarily clears `0x404154` through `nvkm_mask()`, generates attribute buffer state, runs unknown common setup, floorsweeps hardware state, clears eight distribution-skip registers, writes total TPC/GPC topology to `0x405b00`, sets bit `0x08000000` at `0x5044b0`, restores the idle timeout, applies method state, applies ICMD/bundle state, and finally patches pagepool and bundle context addresses.

## Dependencies
- Includes `ctxgf100.h` and `gf100.h`.
- Includes `<subdev/mc.h>`, although this file's visible code mainly uses device MMIO helpers.
- Reuses GK104 bundle/pagepool/unknown callbacks and GF100/GF117 attribute and topology helpers.

## Integration Points
- `gk20a_grctx` provides the selected context function table for GK20A.
- The custom `.main` bypasses several table-pack fields used by discrete Kepler chips; only selected common callbacks are populated.
- The function table sets GK20A-specific bundle size, FIFO depth, token limit, pagepool size, and attribute/alpha counts.

## Risks
- The direct MMIO sequence is ordering-sensitive; moving waits or timeout restoration can introduce hangs.
- Register `0x5044b0` is outside the more common PGRAPH address range and is specific to this platform path.
- The file assumes eight distribution-skip registers and writes topology using `gr->tpc_total` and `gr->gpc_nr`; invalid topology discovery would corrupt the generated context.

## Test/Build Signals
- Build should confirm all common GF100/GK104/GF117 helpers referenced by the function table are available.
- Runtime validation requires GK20A channel creation and context switching on Tegra hardware.
- Failures should be checked around idle waits, timeout restoration at `0x404154`, bundle/pagepool address patching, and floorsweep-derived topology.
