# Research: sources/linux/include/video/gbe.h

## Purpose
`gbe.h` describes the SGI GBE (Graphics Back End) register layout and timing vocabulary used by low-level framebuffer code. It is a hardware contract header: consumers map a GBE register block as `struct sgi_gbe`, then use the named bitfield macros to program timing, DMA planes, color maps, gamma maps, cursor state, and video-capture registers.

## Important APIs/Data Structures
The central data structure is `struct sgi_gbe`, a volatile MMIO layout with large padded regions that preserve the hardware offsets for general control, video timing, overlay plane, framebuffer plane, DID, WID table, color map, gamma map, cursor, and capture registers. `struct gbe_timing_info` packages display-mode timing values, including resolution, blanking, sync windows, field rate, pixel clock, and PLL parameters. `MASK`, `GET`, `SET`, `GET_GBE_FIELD`, and `SET_GBE_FIELD` are the local bitfield helpers. The constants define field MSB/LSB pairs for control/status, dot clock PLL, sync/blank timings, frame DMA, cursor/DID/VC starts, WID table entries, color modes, frame depths, and GBE timing flags.

## Control Flow
The header has no executable driver flow beyond macro expansion. A typical consumer reads or builds a register value, uses `SET_GBE_FIELD()` to place values into documented bit ranges, then writes that value to the corresponding volatile member of `struct sgi_gbe`. Mode setup flows from `struct gbe_timing_info`: compute/program dot clock, set total/sync/blanking windows, set pixel-enable windows, program plane size/control, update WID/cmap/gamma/cursor state, then enable DMA and display timing as needed.

## Dependencies
The header relies on kernel integer types such as `uint32_t` and `u32` being visible before or through normal include context. Its public surface is otherwise self-contained and does not include other headers itself.

## Integration Points
The `struct sgi_gbe` layout integrates with an MMIO mapping for SGI GBE hardware. Timing entries integrate with framebuffer mode selection. WID, color-map, gamma-map, and cursor fields are integration points for fbdev colormap and cursor operations. The DMA-enable fields connect display-plane setup to framebuffer memory management.

## Risks
The padded MMIO structure is offset-sensitive; changing field order, type widths, or padding would break hardware access. Bitfield helpers assume valid MSB/LSB ranges and do not guard against over-wide shifts. Several register fields require magic constants such as `GBE_CRS_MAGIC` and `GBE_PIXEN_MAGIC_*`, so accidental substitution can leave display timing or cursor programming nonfunctional. The comments for PLL `pll_n` and `pll_p` appear swapped, which can mislead readers using the structure manually.

## Test/Build Signals
Build coverage should include any GBE framebuffer translation unit that includes this header and touches `struct sgi_gbe`, `GET_GBE_FIELD`, and `SET_GBE_FIELD`. Runtime signals are successful mode programming, stable sync/blanking, working colormap/gamma updates, and no DMA or FIFO underflow symptoms after plane enable.
