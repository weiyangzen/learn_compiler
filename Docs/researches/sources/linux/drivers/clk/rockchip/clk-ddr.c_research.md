# Research: sources/linux/drivers/clk/rockchip/clk-ddr.c

## Purpose

This file implements a Rockchip DDR clock provider that delegates frequency control to secure firmware through the Rockchip SIP interface. The visible clock object acts as a CCF facade around firmware-managed DRAM rate changes.

## Important APIs/Data Structures

- `struct rockchip_ddrclk` stores the exported `clk_hw`, MMIO base, mux geometry, divider geometry, DDR clock type flag, and lock.
- `rockchip_ddrclk_sip_set_rate()`, `rockchip_ddrclk_sip_recalc_rate()`, and `rockchip_ddrclk_sip_determine_rate()` translate CCF operations into `arm_smccc_smc()` calls using the Rockchip DRAM SIP command IDs.
- `rockchip_ddrclk_get_parent()` reads the mux field from the DDR clock register block and reports the current parent index.
- `rockchip_clk_register_ddrclk()` is the only public constructor and currently supports the `ROCKCHIP_DDRCLK_SIP` backend.

## Control Flow

- Registration allocates `rockchip_ddrclk`, fills in the parent and register metadata, selects the SIP-backed `clk_ops`, and registers the resulting clock with CCF.
- `determine_rate` asks firmware to round the requested DRAM frequency using `ROCKCHIP_SIP_CONFIG_DRAM_ROUND_RATE`.
- `set_rate` takes the driver lock and issues `ROCKCHIP_SIP_CONFIG_DRAM_SET_RATE` through SMCCC, returning the secure monitor result code directly.
- `recalc_rate` asks firmware for the current DRAM rate via `ROCKCHIP_SIP_CONFIG_DRAM_GET_RATE` rather than inferring it from local registers.
- Parent reporting is local: the mux field is read from MMIO even though the actual DDR rate selection is firmware-controlled.

## Dependencies

- ARM SMCCC support from `<linux/arm-smccc.h>`.
- Rockchip SIP command definitions from `<soc/rockchip/rockchip_sip.h>`.
- Common clock framework registration and rate callbacks.
- Local Rockchip clock helper definitions from `clk.h`.

## Integration Points

- SoC-specific Rockchip clock drivers register this clock when their DDR frequency scaling is handled by secure firmware rather than direct PLL programming in the kernel.
- Firmware must implement the Rockchip DRAM SIP service for get, round, and set operations.
- The local mux field still ties the clock into the surrounding Rockchip register map and parent topology.

## Risks

- The clock’s functional behavior depends on firmware correctness and availability. If the SIP handler is missing or buggy, the CCF facade cannot recover locally.
- `set_rate` returns the raw SMCCC result code from firmware. Callers must tolerate firmware-defined failure semantics.
- Divider metadata is stored but not used by the SIP implementation in this file, so it mainly exists for interface consistency rather than active control logic.

## Test/Build Signals

- Build signal: this file depends on ARM SMCCC and Rockchip SIP headers and is linked into the shared Rockchip clock object.
- Registration signal: any unsupported `ddr_flag` causes `rockchip_clk_register_ddrclk()` to fail with `-EINVAL`.
- Runtime signal: successful frequency changes should show matching values from subsequent `recalc_rate()` firmware queries.
- Firmware signal: `determine_rate()` and `set_rate()` exercise distinct SIP commands, so a platform can build successfully yet still fail at runtime if its secure monitor lacks one of them.
