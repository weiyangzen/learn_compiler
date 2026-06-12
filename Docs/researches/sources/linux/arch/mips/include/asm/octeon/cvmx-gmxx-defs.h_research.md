# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-gmxx-defs.h

## Purpose
Defines the GMX MAC/register contract for Octeon packet interfaces. The header maps per-port and per-block CSR addresses and exposes union layouts for receive, transmit, XAUI, and SPI-facing GMX state.

## Important APIs/Data Structures
- `CVMX_GMXX_*` CSR address macros, especially per-port forms such as `CVMX_GMXX_RXX_FRM_MAX(offset, block_id)`, `CVMX_GMXX_RXX_FRM_MIN(offset, block_id)`, `CVMX_GMXX_RXX_RX_INBND(offset, block_id)`, `CVMX_GMXX_TXX_CLK(offset, block_id)`, and SPI forms such as `CVMX_GMXX_TX_SPI_CTL(block_id)`.
- Union register views including `cvmx_gmxx_prtx_cfg`, `cvmx_gmxx_rxx_frm_ctl`, `cvmx_gmxx_rxx_int_en`, `cvmx_gmxx_rxx_int_reg`, `cvmx_gmxx_txx_thresh`, `cvmx_gmxx_tx_int_en`, `cvmx_gmxx_tx_int_reg`, `cvmx_gmxx_tx_spi_ctl`, and `cvmx_gmxx_tx_xaui_ctl`.
- `__cvmx_interrupt_gmxx_enable(int interface)` is the only declared routine and serves as the handoff from raw register definitions to interrupt setup code.

## Control Flow
This header does not implement an algorithm itself. Consumers compute a CSR address from interface, block, and port indices, load or store a `u64`, then interpret it through the matching union view. Higher-level helper code uses the register families in a predictable sequence: configure interface mode, set RX/TX framing limits, enable interrupts, and then poll or clear status registers during bring-up and fault handling.

## Dependencies
- Relies on low-level CSR infrastructure such as `CVMX_ADD_IO_SEG`, fixed `uint64_t` layouts, and Octeon bitfield-endianness conventions.
- The single declared function implies a dependency on an implementation unit that actually programs GMX interrupt enables.
- The file is self-contained at the include level, so most coupling is semantic rather than through direct `#include` lines.

## Integration Points
- Used by packet-I/O helpers that manage RGMII, XAUI, and SPI MAC blocks.
- Feeds interface bring-up code that needs packet size limits, port configuration, pause/backpressure behavior, and TX/RX interrupt state.
- The register unions are also the stable decoding surface for board diagnostics and low-level error handling.

## Risks
- Address macros mask `offset` and `block_id`, so callers can silently hit the wrong port or interface if they pass an out-of-range index.
- The header mixes generic and media-specific registers; using XAUI fields on an RGMII path or vice versa would produce believable but wrong hardware writes.
- Interrupt and frame-control unions are hardware contracts, so changing field layout assumptions can break link bring-up without causing a compile-time failure.

## Test/Build Signals
- Build coverage mostly comes from successful inclusion by GMX helper and driver code; compile failures usually indicate type, macro, or prototype drift.
- Runtime signals are more meaningful: failed port bring-up, stuck link state, unexpected pause/backpressure behavior, or GMX interrupt storms point back to this register contract.
